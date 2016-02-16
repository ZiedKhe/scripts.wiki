## Update/Upgrade your server:

    sudo apt-get update
    sudo apt-get upgrade -y

## Install and Configure Nginx

    sudo apt-get install nginx

### Generate SSH key

    sudo mkdir /etc/nginx/ssl
    cd /etc/nginx/ssl
    sudo openssl genrsa -des3 -passout pass:x -out server.pass.key 2048
    sudo openssl rsa -passin pass:x -in server.pass.key -out server.key
    sudo rm server.pass.key
    sudo openssl req -new -key server.key -out server.csr
    sudo openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

### Create Nginx server block 
**(Warning: adapt _your_server_here.com_)**

    sudo vim /etc/nginx/sites-available/_your_server_here.com_

Copy Paste the following content (Warning: _adapt your_server_here.com_)
    
    upstream oddo {
        server 127.0.0.1:8069;
    }

    server {
        listen      443 default;
        server_name _your_server_here.com_;

        access_log  /var/log/nginx/oddo.access.log;
        error_log   /var/log/nginx/oddo.error.log;

        ssl on;
        ssl_certificate     /etc/nginx/ssl/server.crt;
        ssl_certificate_key /etc/nginx/ssl/server.key;
        keepalive_timeout   60;

        ssl_ciphers             HIGH:!ADH:!MD5;
        ssl_protocols           SSLv3 TLSv1;
        ssl_prefer_server_ciphers on;

        proxy_buffers 16 64k;
        proxy_buffer_size 128k;

        location / {
            proxy_pass  http://oddo;
            proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
            proxy_redirect off;

            proxy_set_header    Host            $host;
            proxy_set_header    X-Real-IP       $remote_addr;
            proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header    X-Forwarded-Proto https;
        }

        location ~* /web/static/ {
            proxy_cache_valid 200 60m;
            proxy_buffering on;
            expires 864000;
            proxy_pass http://oddo;
        }
    }

    server {
        listen      80;
        server_name _your_server_here.com_;

        add_header Strict-Transport-Security max-age=2592000;
        rewrite ^/.*$ https://$host$request_uri? permanent;
    }

## Activate the server 

    sudo ln -s /etc/nginx/sites-available/_your_server_here.com_ /etc/nginx/sites-enabled/_your_server_here.com_
    sudo /etc/init.d/nginx restart