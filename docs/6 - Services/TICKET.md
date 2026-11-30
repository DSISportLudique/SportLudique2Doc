# Ticketing

Source: https://github.com/freescout-help-desk/freescout/wiki/Installation-Guide

## Dependencies

```
sudo apt-get update
sudo apt remove apache2
sudo apt install nginx
sudo rm /var/www/html/*nginx*.html
sudo apt install php8.5-fpm php8.5 php8.5-mysql php8.5-mbstring php8.5-xml php8.5-zip php8.5-gd php8.5-curl php8.5-intl
sudo apt install mysql-server libmysqlclient-dev
sudo apt install git
```

## PHP

```
sudo -- "$SHELL" -c "echo 'cgi.fix_pathinfo=0' >> /etc/php/8.5/fpm/php.ini"
```

## MySQL

```
mysql -u root -p
```

```
CREATE DATABASE `freescout` CHARSET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON `freescout`.* TO `freescout`@`localhost` IDENTIFIED BY "password";
```

## Application

```
sudo mkdir -p /var/www/html
sudo chown www-data:www-data /var/www/html
cd /var/www/html
sudo git clone https://github.com/freescout-help-desk/freescout .
```

## Web Server

```
sudo chown -R www-data:www-data /var/www/html

sudo  usermod -g www-data freescout #Add yourself to the group www-data

find /var/www/html -type f -exec chmod 664 {} \;
find /var/www/html -type d -exec chmod 775 {} \;
```

### NGINX

```
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/example.com
sudo rm /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/support.blois.sportludique.fr /etc/nginx/sites-enabled/support.blois.sportludique.fr
sudo nano /etc/nginx/sites-enabled/support.blois.sportludique.fr
```

#### /etc/nginx/sites-enabled/ 
```
server {
    listen 443 ssl;

    server_name support.blois.sportludique.fr;

    root /var/www/html/public;

    index index.php index.html index.htm;

    error_log /var/www/html/storage/logs/web-server.log;

    ssl_certificate /ssl/supp.pem
    ssl_certificate /ssl/supp.key
    ssl_protocols TLSv1.2 TLSv1.3
    ssl_session_cache shared:SSL:10m;
    ss_session_timeout 70;

    # Max. attachment size.
    # It must be also set in PHP.ini via "upload_max_filesize" and "post_max_size" directives.
    client_max_body_size 20M;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    location ~ \.php$ {
	fastcgi_split_path_info ^(.+\.php)(/.+)$;
	fastcgi_pass unix:/run/php/php8.5-fpm.sock;
	fastcgi_index index.php;
	fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	include fastcgi_params;
    }
    # Uncomment this location if you want to improve attachments downloading speed.
    # Also make sure to set APP_DOWNLOAD_ATTACHMENTS_VIA=nginx in the .env file.
    #location ^~ /storage/app/attachment/ {
    #    internal;
    #    alias /var/www/html/storage/app/attachment/;
    #}
    location ~* ^/storage/attachment/ {
        expires 1M;
        access_log off;
        try_files $uri $uri/ /index.php?$query_string;
    }
    # Short expiration for .css and .js files
    location ~* ^/(?:css|js)/.*\.(?:css|js)$ {
        expires 2d;
        access_log off;
        add_header Cache-Control "public, must-revalidate";
        # For dynamic content application adds nosniff by itself
        add_header X-Content-Type-Options "nosniff";
    }
    # Force /storage/* files to be downloaded instead of showing them in the browser.
    # The list should be in sync with /storage/app/public/uploads/.htaccess and /config/app.php
    location ~* ^/storage/.*\.((?!(jpg|jpeg|jfif|pjpeg|pjp|apng|bmp|gif|ico|cur|png|tif|tiff|webp|pdf|txt|diff|patch|json|mp3|wav|ogg|wma)).)*$ {
        add_header Content-disposition "attachment; filename=$2";
        add_header X-Content-Type-Options "nosniff";
        default_type application/octet-stream;
    }
    # Long expiration for files in /storage or any files having dot in their names
    location ~* ^/(storage/|.*\.).*$ {
        expires 1M;
        access_log off;
        add_header Cache-Control "public";
        # For dynamic content application adds nosniff by itself
        add_header X-Content-Type-Options "nosniff";
    }
    location ~ /\. {
        deny  all;
    }
}
```

```
sudo nginx -t
sudo systemctl restart nginx
```

**Faire signer le certificat à la CA de Blois.**
**Rajouter l'enregistrement 'support' dans le DNS et dans le reverse proxy**

### Cron

```
sudo crontab -e
0 12 * * * /usr/bin/certbot renew --quiet
0 1 * * * /var/www/html/tools/update.sh --yes >> /var/www/html/storage/logs/update.log

sudo crontab -u www-data -e
* * * * * php /var/www/html/artisan schedule:run >> /dev/null 2>&1
* * * * * export PHP_PATH=/usr/local/bin/php-8.5; $PHP_PATH /var/www/html/artisan schedule:run >> /dev/null 2>&1
```

### Install Application

Aller sur `https://support.blois.sportludique.fr`, setup l'application avec le bon serveur de base de donnée.

### Application

Créer un user pour chaque utilisateur
Créer une boite de récéption nommée "TICKET" et permettre chaque utilisateur à y accéder

### Mail

Setup la connexion au service IMAP et au service SMTP avec le même user; appuyer sur test pour la partie IMAP et vérifier que le mail arrive; la partie SMTP se vérifie à la simple connexion.
Donner le certificat root au serveur de tickets
```
vim /etc/php/8.5/fpm/php.ini

[openssl]
extension=openssl
openssl.cafile=/etc/ssl/sportludique-root.crt.pem
```

### Redémarrer les services

```
nginx -t
service nginx restart
service php8.5-fpm restart
sudo php /var/www/html/artisan freescout:clear-cache
sudo php /var/www/html/artisan cache:clear
```
