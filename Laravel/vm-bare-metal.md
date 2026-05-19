````markdown
# Ubuntu VM Setup Documentation – NGINX + PostgreSQL + Laravel Deployment

## Server Overview

This document describes the setup and troubleshooting process for deploying the Plato Laravel application on an Ubuntu VM using:

- Ubuntu Server
- NGINX
- PHP 8.3
- PostgreSQL
- Redis
- Laravel 12
- SSL via Let's Encrypt

Repository deployed:

https://github.com/SMSONE/plato.git

---

# 1. Initial Server Preparation

## Update Packages

```bash
sudo apt update && sudo apt upgrade -y
```

---

# 2. Install NGINX

## Install NGINX

```bash
sudo apt install nginx -y
```

## Enable and Start NGINX

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

## Verify Status

```bash
sudo systemctl status nginx
```

---

# 3. Install PostgreSQL

## Install PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib -y
```

## Enable and Start PostgreSQL

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

## Create Database and User

```bash
sudo -i -u postgres
psql
```

```sql
CREATE DATABASE plato_db;

CREATE USER plato_user WITH ENCRYPTED PASSWORD 'StrongPassword';

GRANT ALL PRIVILEGES ON DATABASE plato_db TO plato_user;
```

Exit:

```sql
\q
```

---

# 4. Clone Application Repository

## Navigate to Web Root

```bash
cd /var/www/html
```

## Install Git (if missing)

```bash
sudo apt install git -y
```

## Clone Repository

```bash
sudo git clone https://github.com/SMSONE/plato.git
```

---

# 5. Install PHP 8.3

Laravel 12 requires PHP 8.2+.

## Add PHP Repository

```bash
sudo apt install software-properties-common ca-certificates lsb-release apt-transport-https -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

---

## Install PHP 8.3 and Extensions

```bash
sudo apt install php8.3 php8.3-fpm php8.3-cli php8.3-common \
php8.3-pgsql php8.3-mbstring php8.3-xml php8.3-zip \
php8.3-curl php8.3-bcmath php8.3-intl php8.3-soap \
php8.3-simplexml php8.3-gd php8.3-redis unzip curl -y
```

---

## Set PHP 8.3 as Default

```bash
sudo update-alternatives --set php /usr/bin/php8.3
```

Verify:

```bash
php -v
```

---

# 6. Install Redis

## Install Redis Server

```bash
sudo apt install redis-server php8.3-redis -y
```

## Restart Services

```bash
sudo systemctl restart redis-server
sudo systemctl restart php8.3-fpm
```

## Verify Redis

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

---

# 7. Configure NGINX for Laravel

## Create Virtual Host

```bash
sudo nano /etc/nginx/sites-available/emis-dev
```

## NGINX Configuration

```nginx
server {
    listen 80;
    server_name plato.emis-dev.ug;

    root /var/www/html/plato/public;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

---

## Enable Site

```bash
sudo ln -s /etc/nginx/sites-available/emis-dev /etc/nginx/sites-enabled/
```

---

## Test Configuration

```bash
sudo nginx -t
```

---

## Restart NGINX

```bash
sudo systemctl restart nginx
```

---

# 8. Install Composer Dependencies

## Navigate to Project

```bash
cd /var/www/html/plato
```

## Install Composer Dependencies

```bash
composer install
```

---

# 9. Laravel Environment Setup

## Create Environment File

```bash
cp .env.example .env
```

## Generate Application Key

```bash
php artisan key:generate
```

---

# 10. Set File Permissions

```bash
sudo chown -R www-data:www-data /var/www/html/plato
sudo chmod -R 775 storage bootstrap/cache
```

---

# 11. Configure SSL with Certbot

## Install Certbot

```bash
sudo apt install certbot python3-certbot-nginx -y
```

## Generate SSL Certificate

```bash
sudo certbot --nginx
```

Select redirect option when prompted.

---

# Issues Encountered and Resolutions

---

## Issue 1: APT Lock Error

### Error

```text
Could not get lock /var/lib/dpkg/lock-frontend
```

### Cause

Another apt process was running.

### Resolution

Waited for process completion or terminated stuck process:

```bash
sudo kill -9 <PID>
sudo dpkg --configure -a
```

---

## Issue 2: Composer PHP Version Mismatch

### Error

```text
Root composer.json requires php ^8.2
```

### Cause

Server had PHP 8.1 installed.

### Resolution

Installed PHP 8.3 and updated alternatives:

```bash
sudo update-alternatives --set php /usr/bin/php8.3
```

---

## Issue 3: Missing PHP Extensions

### Missing Extensions

- simplexml
- zip
- soap
- xml
- gd
- redis

### Resolution

Installed required extensions:

```bash
sudo apt install php8.3-xml php8.3-zip php8.3-soap php8.3-gd php8.3-redis -y
```

---

## Issue 4: Composer Repository Not Found

### Error

```text
Repository not found
```

### Cause

Old package reference:

```text
afromanSR/laravel-nira-api
```

### Resolution

Updated dependency to:

```json
"clintonnkesiga/laravel-nira-api": "^1.0"
```

Cleared cache and removed old lock/vendor:

```bash
rm -rf vendor
rm -f composer.lock
composer clear-cache
```

---

## Issue 5: NGINX 502 Bad Gateway

### Cause

NGINX was configured to use:

```text
php8.4-fpm.sock
```

while PHP 8.3 was installed.

### Resolution

Updated:

```nginx
fastcgi_pass unix:/run/php/php8.3-fpm.sock;
```

Verified using:

```bash
grep -R "php8.4-fpm.sock" /etc/nginx/
```

---

## Issue 6: Duplicate fastcgi_pass Directive

### Error

```text
"fastcgi_pass" directive is duplicate
```

### Cause

Two fastcgi_pass entries existed in the same block.

### Resolution

Removed the duplicate entry.

---

## Issue 7: Redis Class Not Found

### Error

```text
Class "Redis" not found
```

### Resolution

Installed Redis extension:

```bash
sudo apt install php8.3-redis redis-server -y
```

---

# Useful Troubleshooting Commands

## NGINX Logs

```bash
sudo tail -f /var/log/nginx/error.log
```

## Laravel Logs

```bash
tail -f storage/logs/laravel.log
```

## Test NGINX Config

```bash
sudo nginx -t
```

## Restart Services

```bash
sudo systemctl restart nginx
sudo systemctl restart php8.3-fpm
sudo systemctl restart redis-server
```

---

# Final Verification Checklist

- [x] NGINX installed and running
- [x] PostgreSQL installed and configured
- [x] PHP 8.3 installed
- [x] Required PHP extensions installed
- [x] Redis installed
- [x] Laravel dependencies installed
- [x] NGINX virtual host configured
- [x] SSL configured with Let's Encrypt
- [x] File permissions configured
- [x] Laravel environment initialized

---

# References

- Laravel Documentation: https://laravel.com/docs
- NGINX Documentation: https://nginx.org/en/docs/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- PHP Documentation: https://www.php.net/docs.php
- Redis Documentation: https://redis.io/docs/
- Certbot Documentation: https://certbot.eff.org/
````
