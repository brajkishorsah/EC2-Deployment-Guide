# PayAiro Fast API — EC2 Deployment Guide

> **Complete, production-ready deployment documentation for the PayAiro Django REST API
> on AWS EC2.** Follow the steps in order — every command is copy-paste ready.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [EC2 Instance Setup](#2-ec2-instance-setup)
3. [Server Initial Configuration](#3-server-initial-configuration)
4. [PostgreSQL Database Setup](#4-postgresql-database-setup)
5. [Redis Setup](#5-redis-setup)
6. [Project Deployment](#6-project-deployment)
7. [Python & pip Dependency Management](#7-python--pip-dependency-management)
8. [Environment Configuration (.env)](#8-environment-configuration-env)
9. [Django Setup Commands](#9-django-setup-commands)
10. [Gunicorn (WSGI Application Server)](#10-gunicorn-wsgi-application-server)
11. [Nginx (Reverse Proxy + SSL)](#11-nginx-reverse-proxy--ssl)
12. [SSL/TLS Certificate (Let's Encrypt)](#12-ssltls-certificate-lets-encrypt)
13. [Systemd Services (Auto-start on Boot)](#13-systemd-services-auto-start-on-boot)
14. [AWS Secrets Manager Integration](#14-aws-secrets-manager-integration)
15. [Firebase Cloud Messaging Setup](#15-firebase-cloud-messaging-setup)
16. [Automated Deployment Script](#16-automated-deployment-script)
17. [Log Management](#17-log-management)
18. [Monitoring & Health Check](#18-monitoring--health-check)
19. [Troubleshooting](#19-troubleshooting)
20. [Quick Reference Commands](#20-quick-reference-commands)

---

## 1. Prerequisites

| Requirement       | Minimum                                    |
| ----------------- | ------------------------------------------ |
| AWS Account       | With EC2, RDS (optional), Secrets Manager  |
| EC2 Instance      | Ubuntu 22.04 / 24.04 LTS, t3.small+       |
| Python            | 3.12+                                      |
| PostgreSQL        | 14+ (local or RDS)                         |
| Redis             | 7+ (local or ElastiCache)                  |
| Domain            | e.g. `pa-fastapi.payairo.com` (A-record → EC2 public IP) |
| Security Group    | Ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)   |

---

## 2. EC2 Instance Setup

### 2.1 Launch Instance (AWS Console or CLI)

```bash
# CLI example — adjust AMI, key-pair, SG, subnet to your account
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.small \
  --key-name payairo-key \
  --security-group-ids sg-xxxxxxxxx \
  --subnet-id subnet-xxxxxxxxx \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=payairo-api}]' \
  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":30,"VolumeType":"gp3"}}]'
```

### 2.2 Security Group Rules

| Type    | Port  | Source          | Purpose                 |
| ------- | ----- | --------------- | ----------------------- |
| SSH     | 22    | Your IP only    | Admin access            |
| HTTP    | 80    | 0.0.0.0/0       | Redirect to HTTPS       |
| HTTPS   | 443   | 0.0.0.0/0       | API traffic             |
| Custom  | 5432  | EC2 SG only     | PostgreSQL (if local)   |
| Custom  | 6379  | EC2 SG only     | Redis (if local)        |

### 2.3 SSH into the Instance

```bash
ssh -i ~/.ssh/payairo-key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

## 3. Server Initial Configuration

### 3.1 System Update

```bash
sudo apt update && sudo apt upgrade -y
```

### 3.2 Install System Dependencies

```bash
sudo apt install -y \
  python3.12 python3.12-venv python3.12-dev \
  build-essential libpq-dev libffi-dev libssl-dev \
  nginx certbot python3-certbot-nginx \
  git curl wget unzip \
  postgresql-client redis-tools \
  supervisor
```

> If `python3.12` is not available, install via `deadsnakes` PPA:
> ```bash
> sudo add-apt-repository ppa:deadsnakes/ppa -y
> sudo apt update && sudo apt install -y python3.12 python3.12-venv python3.12-dev
> ```

### 3.3 Create Application User & Directories

```bash
# Create a dedicated system user (no login shell)
sudo useradd --system --shell /bin/false --home /opt/payairo payairo

# Create project directories
sudo mkdir -p /opt/payairo/app
sudo mkdir -p /opt/payairo/venv
sudo mkdir -p /opt/payairo/logs
sudo mkdir -p /opt/payairo/media
sudo mkdir -p /opt/payairo/staticfiles
sudo mkdir -p /var/log/payairo

# Set ownership
sudo chown -R payairo:payairo /opt/payairo
sudo chown -R payairo:payairo /var/log/payairo
```

---

## 4. PostgreSQL Database Setup

### Option A: Local PostgreSQL (on the same EC2)

```bash
# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Start & enable
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create database and user
sudo -u postgres psql <<EOF
CREATE USER pafastdba WITH PASSWORD 'YOUR_STRONG_DB_PASSWORD';
CREATE DATABASE db4pafastapi OWNER pafastdba;
ALTER USER pafastdba CREATEDB;
GRANT ALL PRIVILEGES ON DATABASE db4pafastapi TO pafastdba;
\q
EOF
```

### Option B: AWS RDS (Recommended for Production)

1. Create an RDS PostgreSQL instance from the AWS Console.
2. Set DB identifier: `payairo-db`
3. Master username: `pafastdba`
4. Enable **Multi-AZ** for production.
5. Place in the **same VPC** as your EC2 instance.
6. Security Group: allow port `5432` from EC2 security group only.
7. Note the RDS endpoint — use it as `DATABASE_HOST` in your `.env`.

### Verify Connection

```bash
psql -h <DATABASE_HOST> -U pafastdba -d db4pafastapi -W
# Enter the password when prompted
# You should see the psql prompt: db4pafastapi=>
```

---

## 5. Redis Setup

### Option A: Local Redis (on the same EC2)

```bash
# Install Redis
sudo apt install -y redis-server

# Configure Redis to bind to localhost only
sudo sed -i 's/^bind .*/bind 127.0.0.1 ::1/' /etc/redis/redis.conf
sudo sed -i 's/^# requirepass .*/requirepass YOUR_REDIS_PASSWORD/' /etc/redis/redis.conf

# Restart and enable
sudo systemctl restart redis-server
sudo systemctl enable redis-server

# Verify
redis-cli -a YOUR_REDIS_PASSWORD ping
# Expected output: PONG
```

### Option B: AWS ElastiCache (Recommended for Production)

1. Create an ElastiCache Redis cluster in the **same VPC**.
2. Use the ElastiCache endpoint as `REDIS_URL` in `.env`.

---

## 6. Project Deployment

### 6.1 Clone the Repository

```bash
sudo -u payairo -s /bin/bash
cd /opt/payairo/app

# Clone (use deploy key or HTTPS token)
git clone https://github.com/YOUR_ORG/payairo-fast-app.git .

# Or if repo already cloned, pull latest
git pull origin main
exit
```

### 6.2 Set Correct Permissions

```bash
sudo chown -R payairo:payairo /opt/payairo/app
sudo chmod -R 750 /opt/payairo/app
```

---

## 7. Python & pip Dependency Management

### 7.1 Create Virtual Environment

```bash
sudo -u payairo -s /bin/bash
cd /opt/payairo

# Create venv with Python 3.12
python3.12 -m venv /opt/payairo/venv

# Activate the virtual environment
source /opt/payairo/venv/bin/activate
```

### 7.2 Upgrade pip, setuptools, wheel

```bash
pip install --upgrade pip setuptools wheel
```

### 7.3 Install Project Dependencies

The project's `requirements.txt` contains all required packages:

```
Django>=5.0,<6.1
django-cors-headers>=4.3,<5
Pillow>=10.0
psycopg[binary]>=3.1
djangorestframework>=3.15
djangorestframework-simplejwt>=5.3,<6
python-dotenv>=1.0
boto3>=1.34
httpx>=0.27
requests>=2.31,<3
redis>=5.0
twilio>=9.0,<10
firebase-admin>=6.5,<7
```

Install all dependencies:

```bash
pip install -r /opt/payairo/app/requirements.txt
```

### 7.4 Install Gunicorn (WSGI Server)

```bash
pip install gunicorn
```

### 7.5 Verify All Packages

```bash
pip list --format=columns
```

### 7.6 Freeze Exact Versions (Optional — for reproducibility)

```bash
pip freeze > /opt/payairo/app/requirements.lock
```

### 7.7 Common pip Issues & Fixes

| Issue | Fix |
| ----- | --- |
| `error: pg_config not found` | `sudo apt install libpq-dev` |
| `Pillow build fails` | `sudo apt install libjpeg-dev zlib1g-dev libfreetype6-dev` |
| `Permission denied` | Use `sudo -u payairo` or activate venv properly |
| `pip: command not found` | Activate venv: `source /opt/payairo/venv/bin/activate` |
| `psycopg build fails` | `sudo apt install python3.12-dev build-essential` |
| Slow pip install | Use `pip install --no-cache-dir -r requirements.txt` |

### 7.8 Adding New Dependencies

When a developer adds a new package:

```bash
# 1. SSH into the server
ssh -i ~/.ssh/payairo-key.pem ubuntu@<EC2_PUBLIC_IP>

# 2. Activate the virtual environment
source /opt/payairo/venv/bin/activate

# 3. Install the new package
pip install <package-name>

# 4. OR re-install all from updated requirements.txt
cd /opt/payairo/app
git pull origin main
pip install -r requirements.txt

# 5. Restart the application
sudo systemctl restart payairo

# 6. Verify
sudo systemctl status payairo
```

---

## 8. Environment Configuration (.env)

### 8.1 Create the .env File

```bash
sudo -u payairo cp /opt/payairo/app/.env.example /opt/payairo/app/.env
sudo chmod 600 /opt/payairo/app/.env
```

### 8.2 Edit .env with Production Values

```bash
sudo -u payairo nano /opt/payairo/app/.env
```

### 8.3 Critical Production Variables

```bash
# ── Core Django ──────────────────────────────────────────────────────
SECRET_KEY=<generate-with-command-below>
DEBUG=False
ALLOWED_HOSTS=pa-fastapi.payairo.com,api.payairo.com

# ── Database (PostgreSQL) ───────────────────────────────────────────
DATABASE_ENGINE=django.db.backends.postgresql
DATABASE_NAME=db4pafastapi
DATABASE_USER=pafastdba
DATABASE_PASSWORD=<YOUR_STRONG_DB_PASSWORD>
DATABASE_HOST=127.0.0.1          # or RDS endpoint
DATABASE_PORT=5432

# ── Redis ────────────────────────────────────────────────────────────
REDIS_URL=redis://:YOUR_REDIS_PASSWORD@127.0.0.1:6379/1

# ── Static & Media Files ────────────────────────────────────────────
STATIC_URL=/static/
STATIC_ROOT=/opt/payairo/staticfiles
MEDIA_URL=media/
MEDIA_ROOT=/opt/payairo/media

# ── Security Hardening (enable AFTER SSL is set up) ─────────────────
SECURE_SSL_REDIRECT=true
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=true
SESSION_COOKIE_SECURE=true
CSRF_COOKIE_SECURE=true

# ── CORS ─────────────────────────────────────────────────────────────
CORS_ALLOWED_ORIGINS=https://app.payairo.com
CORS_ALLOW_CREDENTIALS=true

# ── Logging ──────────────────────────────────────────────────────────
LOG_LEVEL=WARNING
LOG_FILE=/var/log/payairo/app.log
LOG_FILE_MAX_BYTES=10485760
LOG_FILE_BACKUP_COUNT=10

# ── Twilio (SMS OTP) ────────────────────────────────────────────────
TWILIO_ACCOUNT_SID=<your-sid>
TWILIO_AUTH_TOKEN=<your-token>
TWILIO_FROM_NUMBER=<+1XXXXXXXXXX>

# ── ZeptoMail (Email OTP) ───────────────────────────────────────────
ZEPTOMAIL_SMTP_HOST=smtp.zeptomail.in
ZEPTOMAIL_SMTP_PORT=587
ZEPTOMAIL_USERNAME=<your-username>
ZEPTOMAIL_PASSWORD=<your-password>
ZEPTOMAIL_FROM_EMAIL=noreply@payairo.com

# ── Coinme CaaS ─────────────────────────────────────────────────────
CAAS_ENABLED=True
CAAS_API_BASE_URL=https://caas.coinme.com/services
CAAS_OAUTH_TOKEN_URL=https://caas.coinme.com/services/authorize
CAAS_CLIENT_ID=<your-partner-id>
CAAS_CLIENT_SECRET=<your-client-secret>

# ── Firebase (Push Notifications) ────────────────────────────────────
FIREBASE_ENABLED=True
FIREBASE_PROJECT_ID=payairo-13cfd
FIREBASE_CREDENTIALS_FILE=/opt/payairo/app/secrets/firebase-sa.json

# ── AWS Secrets Manager (Optional — overrides .env values) ──────────
# AWS_SECRETS_ENABLED=true
# AWS_SECRETS_MANAGER_SECRET_ID=payairo-fast-api/production/app
# AWS_REGION=ap-south-1
```

### 8.4 Generate SECRET_KEY

```bash
source /opt/payairo/venv/bin/activate
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Copy the output into `SECRET_KEY=` in your `.env`.

---

## 9. Django Setup Commands

```bash
# Activate venv
source /opt/payairo/venv/bin/activate
cd /opt/payairo/app

# Run database migrations
python manage.py migrate

# Collect static files (admin CSS/JS, DRF browsable API assets)
python manage.py collectstatic --noinput

# Create superuser for Django Admin
python manage.py createsuperuser

# Verify configuration
python manage.py check --deploy
```

---

## 10. Gunicorn (WSGI Application Server)

### 10.1 Create Gunicorn Config

```bash
sudo nano /opt/payairo/gunicorn.conf.py
```

```python
# /opt/payairo/gunicorn.conf.py

import multiprocessing

# Binding
bind = "127.0.0.1:8000"

# Workers = (2 × CPU cores) + 1
workers = multiprocessing.cpu_count() * 2 + 1

# Worker class
worker_class = "sync"

# Timeout (increase for slow upstream APIs like Coinme)
timeout = 120
graceful_timeout = 30
keepalive = 5

# Logging
accesslog = "/var/log/payairo/gunicorn-access.log"
errorlog = "/var/log/payairo/gunicorn-error.log"
loglevel = "warning"

# Process naming
proc_name = "payairo-api"

# Security
limit_request_line = 8190
limit_request_fields = 100
limit_request_field_size = 8190

# Preload app for faster worker startup
preload_app = True
```

### 10.2 Test Gunicorn Manually

```bash
source /opt/payairo/venv/bin/activate
cd /opt/payairo/app

gunicorn config.wsgi:application -c /opt/payairo/gunicorn.conf.py
# Ctrl+C to stop after verifying it starts without errors
```

---

## 11. Nginx (Reverse Proxy + SSL)

### 11.1 Create Nginx Server Block

```bash
sudo nano /etc/nginx/sites-available/payairo
```

```nginx
# /etc/nginx/sites-available/payairo

# Rate limiting zone
limit_req_zone $binary_remote_addr zone=api:10m rate=30r/s;

# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name pa-fastapi.payairo.com;
    return 301 https://$host$request_uri;
}

# Main HTTPS server
server {
    listen 443 ssl http2;
    server_name pa-fastapi.payairo.com;

    # SSL certificates (managed by Certbot — see Step 12)
    ssl_certificate     /etc/letsencrypt/live/pa-fastapi.payairo.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/pa-fastapi.payairo.com/privkey.pem;
    include             /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam         /etc/letsencrypt/ssl-dhparams.pem;

    # Security headers
    add_header X-Frame-Options       "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection      "1; mode=block" always;
    add_header Referrer-Policy        "same-origin" always;

    # Max upload size (for KYC documents, profile images)
    client_max_body_size 20M;

    # Static files (collectstatic output)
    location /static/ {
        alias /opt/payairo/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Media files (user uploads)
    location /media/ {
        alias /opt/payairo/media/;
        expires 7d;
        access_log off;
    }

    # Proxy to Gunicorn
    location / {
        limit_req zone=api burst=60 nodelay;

        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;  # REQUIRED for Django HTTPS detection

        proxy_connect_timeout 60s;
        proxy_send_timeout    120s;
        proxy_read_timeout    120s;
    }

    # Block access to sensitive files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    # Access & error logs
    access_log /var/log/nginx/payairo-access.log;
    error_log  /var/log/nginx/payairo-error.log warn;
}
```

### 11.2 Enable the Site

```bash
sudo ln -sf /etc/nginx/sites-available/payairo /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default

# Test nginx config
sudo nginx -t

# Reload nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
```

---

## 12. SSL/TLS Certificate (Let's Encrypt)

### 12.1 Obtain Certificate

> **Important:** Before running this, temporarily comment out the `ssl_certificate`
> lines in the Nginx config (or use the HTTP-only server block first), because the
> cert files don't exist yet.

```bash
# Stop nginx temporarily if needed
sudo systemctl stop nginx

# Obtain certificate (standalone mode)
sudo certbot certonly --standalone -d pa-fastapi.payairo.com

# Or use nginx plugin (if nginx is running with port 80 open)
sudo certbot --nginx -d pa-fastapi.payairo.com
```

### 12.2 Auto-Renewal

```bash
# Test auto-renewal
sudo certbot renew --dry-run

# Certbot auto-installs a systemd timer. Verify:
sudo systemctl list-timers | grep certbot
```

### 12.3 Restart Nginx with SSL

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## 13. Systemd Services (Auto-start on Boot)

### 13.1 Gunicorn Service

```bash
sudo nano /etc/systemd/system/payairo.service
```

```ini
[Unit]
Description=PayAiro Django API (Gunicorn)
After=network.target postgresql.service redis-server.service
Wants=postgresql.service redis-server.service

[Service]
Type=notify
User=payairo
Group=payairo
RuntimeDirectory=payairo
WorkingDirectory=/opt/payairo/app
Environment="PATH=/opt/payairo/venv/bin:/usr/local/bin:/usr/bin"
EnvironmentFile=/opt/payairo/app/.env
ExecStart=/opt/payairo/venv/bin/gunicorn config.wsgi:application \
          --config /opt/payairo/gunicorn.conf.py
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=mixed
TimeoutStopSec=30
Restart=always
RestartSec=5
StandardOutput=append:/var/log/payairo/gunicorn-stdout.log
StandardError=append:/var/log/payairo/gunicorn-stderr.log

# Security hardening
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/opt/payairo/media /var/log/payairo /opt/payairo/staticfiles
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

### 13.2 Enable and Start

```bash
sudo systemctl daemon-reload
sudo systemctl enable payairo
sudo systemctl start payairo
sudo systemctl status payairo
```

### 13.3 Service Management Commands

```bash
# Start the service
sudo systemctl start payairo

# Stop the service
sudo systemctl stop payairo

# Restart the service (full restart — brief downtime)
sudo systemctl restart payairo

# Graceful reload (zero-downtime — sends HUP to Gunicorn master)
sudo systemctl reload payairo

# View status
sudo systemctl status payairo

# View logs
sudo journalctl -u payairo -f            # Live tail
sudo journalctl -u payairo --since today  # Today's logs
```

---

## 14. AWS Secrets Manager Integration

The app natively supports loading secrets from AWS Secrets Manager (see
`config/aws_secrets.py`). This is **recommended for production** over storing
sensitive values in `.env`.

### 14.1 Create the Secret

```bash
# Using the included script
source /opt/payairo/venv/bin/activate
cd /opt/payairo/app

python scripts/push_env_to_aws_secret.py \
  --env-file .env \
  --secret-id payairo-fast-api/production/app \
  --region ap-south-1
```

### 14.2 Enable in .env

```bash
# Add these to .env — the app will fetch secrets on startup
AWS_SECRETS_ENABLED=true
AWS_SECRETS_MANAGER_SECRET_ID=payairo-fast-api/production/app
AWS_REGION=ap-south-1
```

### 14.3 IAM Role (EC2 Instance Profile)

Attach an IAM role to your EC2 instance with this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:ACCOUNT_ID:secret:payairo-fast-api/*"
    }
  ]
}
```

> With AWS Secrets Manager enabled, the app will override `.env` values with
> values from the secret. Keys supported: `SECRET_KEY`, `DATABASE_*`, `REDIS_URL`,
> `CAAS_CLIENT_*`, `TWILIO_*`, `VONAGE_*`, `ZEPTOMAIL_*`, and more. See
> `config/aws_secrets.py` → `APP_SECRET_KEYS` for the full list.

---

## 15. Firebase Cloud Messaging Setup

### 15.1 Place the Service Account Key

```bash
sudo mkdir -p /opt/payairo/app/secrets
# Copy your Firebase service account JSON to:
sudo cp firebase-sa.json /opt/payairo/app/secrets/firebase-sa.json
sudo chown payairo:payairo /opt/payairo/app/secrets/firebase-sa.json
sudo chmod 600 /opt/payairo/app/secrets/firebase-sa.json
```

### 15.2 Configure in .env

```bash
FIREBASE_ENABLED=True
FIREBASE_PROJECT_ID=payairo-13cfd
FIREBASE_CREDENTIALS_FILE=/opt/payairo/app/secrets/firebase-sa.json
```

---

## 16. Automated Deployment Script

Save this script on the server for one-command deployments:

```bash
sudo nano /opt/payairo/deploy.sh
```

```bash
#!/usr/bin/env bash
# ============================================================================
# PayAiro — Automated Deployment Script
# Usage: sudo bash /opt/payairo/deploy.sh [branch]
# ============================================================================

set -euo pipefail

BRANCH="${1:-main}"
APP_DIR="/opt/payairo/app"
VENV_DIR="/opt/payairo/venv"
STATIC_DIR="/opt/payairo/staticfiles"
LOG_DIR="/var/log/payairo"
SERVICE_NAME="payairo"
BACKUP_DIR="/opt/payairo/backups"

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m'

log()   { echo -e "${CYAN}[$(date '+%Y-%m-%d %H:%M:%S')]${NC} $1"; }
ok()    { echo -e "${GREEN}  ✔ $1${NC}"; }
warn()  { echo -e "${YELLOW}  ⚠ $1${NC}"; }
fail()  { echo -e "${RED}  ✘ $1${NC}"; exit 1; }

# ── 0. Pre-flight ────────────────────────────────────────────────────
log "Starting deployment (branch: ${BRANCH})..."

if [ ! -d "$APP_DIR/.git" ]; then
    fail "No git repo found at $APP_DIR"
fi

mkdir -p "$BACKUP_DIR" "$LOG_DIR"

# ── 1. Backup current code ──────────────────────────────────────────
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
log "Backing up current code..."
tar -czf "${BACKUP_DIR}/pre-deploy-${TIMESTAMP}.tar.gz" \
    -C /opt/payairo app \
    --exclude='app/.git' \
    --exclude='app/.venv*' \
    --exclude='app/__pycache__' 2>/dev/null || true
ok "Backup saved: pre-deploy-${TIMESTAMP}.tar.gz"

# Keep only last 5 backups
ls -t "${BACKUP_DIR}"/pre-deploy-*.tar.gz 2>/dev/null | tail -n +6 | xargs -r rm --
ok "Old backups cleaned"

# ── 2. Pull latest code ─────────────────────────────────────────────
log "Pulling latest code..."
cd "$APP_DIR"
sudo -u payairo git fetch origin
sudo -u payairo git checkout "$BRANCH"
sudo -u payairo git pull origin "$BRANCH"
COMMIT=$(sudo -u payairo git rev-parse --short HEAD)
ok "Code updated to ${BRANCH}@${COMMIT}"

# ── 3. Install / update Python dependencies ─────────────────────────
log "Installing Python dependencies..."
source "${VENV_DIR}/bin/activate"
pip install --upgrade pip --quiet
pip install -r requirements.txt --quiet
pip install gunicorn --quiet
ok "Dependencies installed"

# ── 4. Run database migrations ───────────────────────────────────────
log "Running database migrations..."
python manage.py migrate --noinput
ok "Migrations complete"

# ── 5. Collect static files ──────────────────────────────────────────
log "Collecting static files..."
python manage.py collectstatic --noinput --clear --verbosity 0
ok "Static files collected"

# ── 6. Run Django deploy checks ──────────────────────────────────────
log "Running Django deploy checks..."
python manage.py check --deploy 2>&1 | head -20
ok "Deploy checks passed"

# ── 7. Graceful restart ─────────────────────────────────────────────
log "Restarting application..."
sudo systemctl restart "$SERVICE_NAME"
sleep 3

if sudo systemctl is-active --quiet "$SERVICE_NAME"; then
    ok "Service is running"
else
    fail "Service failed to start! Check: sudo journalctl -u $SERVICE_NAME -n 50"
fi

# ── 8. Reload Nginx ──────────────────────────────────────────────────
log "Reloading Nginx..."
sudo nginx -t && sudo systemctl reload nginx
ok "Nginx reloaded"

# ── 9. Health check ──────────────────────────────────────────────────
log "Running health check..."
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/ || echo "000")
if [ "$HTTP_STATUS" = "200" ] || [ "$HTTP_STATUS" = "301" ]; then
    ok "Health check passed (HTTP ${HTTP_STATUS})"
else
    warn "Health check returned HTTP ${HTTP_STATUS} — verify manually"
fi

# ── 10. Summary ──────────────────────────────────────────────────────
echo ""
echo -e "${GREEN}════════════════════════════════════════════════════════════${NC}"
echo -e "${GREEN}  Deployment Complete!${NC}"
echo -e "${GREEN}  Branch : ${BRANCH}${NC}"
echo -e "${GREEN}  Commit : ${COMMIT}${NC}"
echo -e "${GREEN}  Time   : $(date '+%Y-%m-%d %H:%M:%S')${NC}"
echo -e "${GREEN}════════════════════════════════════════════════════════════${NC}"
echo ""
```

```bash
sudo chmod +x /opt/payairo/deploy.sh
sudo chown root:root /opt/payairo/deploy.sh
```

### Usage

```bash
# Deploy from main branch
sudo bash /opt/payairo/deploy.sh

# Deploy from a specific branch
sudo bash /opt/payairo/deploy.sh staging

# Deploy from a feature branch
sudo bash /opt/payairo/deploy.sh feature/new-api
```

---

## 17. Log Management

### 17.1 Log Locations

| Log                     | Path                                          |
| ----------------------- | --------------------------------------------- |
| Django application      | `/var/log/payairo/app.log`                    |
| Gunicorn access         | `/var/log/payairo/gunicorn-access.log`        |
| Gunicorn errors         | `/var/log/payairo/gunicorn-error.log`         |
| Gunicorn stdout/stderr  | `/var/log/payairo/gunicorn-stdout.log`        |
| Nginx access            | `/var/log/nginx/payairo-access.log`           |
| Nginx errors            | `/var/log/nginx/payairo-error.log`            |
| Systemd journal         | `journalctl -u payairo`                       |

### 17.2 Log Rotation (logrotate)

```bash
sudo nano /etc/logrotate.d/payairo
```

```
/var/log/payairo/*.log {
    daily
    missingok
    rotate 90
    compress
    delaycompress
    notifempty
    create 640 payairo payairo
    sharedscripts
    postrotate
        systemctl reload payairo > /dev/null 2>&1 || true
    endscript
}
```

---

## 18. Monitoring & Health Check

### 18.1 Verify the Full Stack

```bash
# 1. Check Gunicorn is running
sudo systemctl status payairo

# 2. Check Nginx is running
sudo systemctl status nginx

# 3. HTTP → HTTPS redirect works
curl -I http://pa-fastapi.payairo.com/
# Expect: 301 → https://...

# 4. HTTPS API root responds
curl -s https://pa-fastapi.payairo.com/ | head -20

# 5. HSTS header is present
curl -sI https://pa-fastapi.payairo.com/ | grep -i strict-transport

# 6. Django deploy checks pass
source /opt/payairo/venv/bin/activate
cd /opt/payairo/app
python manage.py check --deploy

# 7. Verify Django settings at runtime
python manage.py shell -c "
from django.conf import settings as s
print('DEBUG          :', s.DEBUG)
print('SSL_REDIRECT   :', s.SECURE_SSL_REDIRECT)
print('HSTS           :', s.SECURE_HSTS_SECONDS)
print('SESSION_SECURE :', s.SESSION_COOKIE_SECURE)
print('CSRF_SECURE    :', s.CSRF_COOKIE_SECURE)
print('ALLOWED_HOSTS  :', s.ALLOWED_HOSTS)
print('DATABASES      :', s.DATABASES['default']['HOST'])
print('REDIS          :', bool(s.CACHES.get('default', {}).get('LOCATION')))
print('FIREBASE       :', s.FIREBASE_ENABLED)
print('CAAS           :', s.CAAS_ENABLED)
"
```

### 18.2 Simple Uptime Monitor (Cron-based)

```bash
sudo nano /opt/payairo/healthcheck.sh
```

```bash
#!/usr/bin/env bash
# Simple health check — restarts service if it's down
STATUS=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 http://127.0.0.1:8000/ 2>/dev/null)
if [ "$STATUS" != "200" ] && [ "$STATUS" != "301" ]; then
    echo "$(date) - ALERT: PayAiro API is down (HTTP $STATUS). Restarting..." >> /var/log/payairo/healthcheck.log
    sudo systemctl restart payairo
    sleep 5
    NEW_STATUS=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 http://127.0.0.1:8000/ 2>/dev/null)
    echo "$(date) - After restart: HTTP $NEW_STATUS" >> /var/log/payairo/healthcheck.log
fi
```

```bash
sudo chmod +x /opt/payairo/healthcheck.sh

# Run every 2 minutes
(sudo crontab -l 2>/dev/null; echo "*/2 * * * * /opt/payairo/healthcheck.sh") | sudo crontab -
```

---

## 19. Troubleshooting

| Symptom | Cause | Fix |
| ------- | ----- | --- |
| `502 Bad Gateway` | Gunicorn is not running | `sudo systemctl restart payairo && sudo journalctl -u payairo -n 50` |
| `DisallowedHost` | Request host not in `ALLOWED_HOSTS` | Add the hostname to `ALLOWED_HOSTS` in `.env` |
| `Infinite redirect loop` | `SECURE_SSL_REDIRECT=true` but proxy not sending `X-Forwarded-Proto` | Add `proxy_set_header X-Forwarded-Proto $scheme;` in Nginx |
| `OperationalError: connection refused` | PostgreSQL not running or wrong credentials | Check `DATABASE_HOST`, `DATABASE_PASSWORD` in `.env`; run `sudo systemctl status postgresql` |
| `ModuleNotFoundError` | Virtualenv not activated or package missing | `source /opt/payairo/venv/bin/activate && pip install -r requirements.txt` |
| `Static files not loading (404)` | `collectstatic` not run or Nginx alias wrong | Run `python manage.py collectstatic --noinput`; verify Nginx `alias` path |
| `Permission denied` on log files | Wrong ownership on `/var/log/payairo/` | `sudo chown -R payairo:payairo /var/log/payairo` |
| `CSRF verification failed` | Missing CSRF token in POST | API uses `TokenOnlyCsrfMiddleware`; send JWT `Authorization: Bearer ...` header |
| Gunicorn workers timing out | Slow upstream (Coinme API) | Increase `timeout` in `gunicorn.conf.py` (default 120s) |
| `boto3` import error | Not installed in venv | `pip install boto3` |
| Redis connection error | Redis not running or wrong URL | Check `REDIS_URL` in `.env`; run `sudo systemctl status redis-server` |

---

## 20. Quick Reference Commands

### Daily Operations

```bash
# Deploy latest code (one command)
sudo bash /opt/payairo/deploy.sh

# View application logs (live)
sudo tail -f /var/log/payairo/app.log

# View Gunicorn logs
sudo tail -f /var/log/payairo/gunicorn-error.log

# Restart application (full restart)
sudo systemctl restart payairo

# Graceful reload (zero downtime)
sudo systemctl reload payairo

# Restart Nginx
sudo systemctl reload nginx

# Check all services
sudo systemctl status payairo nginx postgresql redis-server
```

### Database Operations

```bash
source /opt/payairo/venv/bin/activate
cd /opt/payairo/app

# Run migrations
python manage.py migrate

# Create new migration
python manage.py makemigrations

# Show pending migrations
python manage.py showmigrations | grep '\[ \]'

# Django shell
python manage.py shell

# Database shell
python manage.py dbshell
```

### Dependency Management

```bash
source /opt/payairo/venv/bin/activate
cd /opt/payairo/app

# Install all dependencies
pip install -r requirements.txt

# Install a specific package
pip install <package-name>

# List installed packages
pip list

# Check for outdated packages
pip list --outdated

# Freeze versions
pip freeze > requirements.lock
```

### Server Maintenance

```bash
# Disk usage
df -h

# Memory usage
free -m

# Running processes
htop

# Check open ports
sudo ss -tlnp

# Check firewall
sudo ufw status

# SSL certificate expiry
sudo certbot certificates
```

---

## File Structure on Server

```
/opt/payairo/
├── app/                          # Git repository (project code)
│   ├── config/                   # Django settings, urls, wsgi
│   ├── users/                    # User management app
│   ├── integrations/             # Coinme CaaS integration
│   ├── payment_transactions/     # Payment processing
│   ├── wallets/                  # Wallet management
│   ├── banking/                  # Banking features
│   ├── notifications/            # FCM push notifications
│   ├── rewards/                  # Rewards system
│   ├── state_compliance/         # State regulatory compliance
│   ├── sdui/                     # Server-driven UI
│   ├── blog/                     # Blog/content
│   ├── merchant_profiles/        # Merchant profiles
│   ├── marketing/                # Marketing module
│   ├── manage.py                 # Django management command
│   ├── requirements.txt          # Python dependencies
│   ├── .env                      # Environment config (600 permissions, never commit!)
│   └── secrets/                  # Firebase SA key, etc. (gitignored)
├── venv/                         # Python virtual environment
├── media/                        # User uploads
├── staticfiles/                  # collectstatic output (served by Nginx)
├── backups/                      # Pre-deploy backups
├── logs/                         # Optional additional logs
├── gunicorn.conf.py              # Gunicorn configuration
├── deploy.sh                     # Automated deployment script
└── healthcheck.sh                # Uptime monitor script

/var/log/payairo/                 # Application logs
/etc/nginx/sites-available/payairo  # Nginx config
/etc/systemd/system/payairo.service # Systemd service
/etc/logrotate.d/payairo          # Log rotation config
```

---

> **Last updated:** June 2026  
> **Project:** PayAiro Fast API  
> **Stack:** Django 5.x · DRF · PostgreSQL · Redis · Gunicorn · Nginx · AWS EC2
