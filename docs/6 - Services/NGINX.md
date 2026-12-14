# NGINX

## Schéma

Machine -> Demande d'URL -> Serveur NGINX -> proxy_pass -> Serveur Web

## Configuration

configuration https pour un serveur Web
```
#/etc/nginx/conf.d/www.conf

server {
    listen 443 ssl;
    server_name www.blois.sportludique.fr;

    access_log /var/log/nginx/www_access.log;

    ssl_certificate /ssl/ngwww.pem;
    ssl_certificate_key /ssl/nginx.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    keepalive_timeout 70;
    gzip on;

    location / {
        proxy_pass https://192.168.32.80:443/;

        proxy_ssl_server_name on;
        proxy_ssl_name www.blois.sportludique.fr;
        proxy_ssl_verify on;
        proxy_ssl_trusted_certificate /ssl/root.pem;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name www.blois.sportludique.fr;
    return 301 https://$host$request_uri/;
}
```
