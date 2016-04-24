## Sources & References: 
* [ReadTheDocs : Let's Encrypt](https://letsencrypt.readthedocs.org/en/latest/)
* [Install Nginx for Odoo](https://www.rosehosting.com/blog/install-odoo-formerly-openerp-with-nginx-on-an-ubuntu-vps/)
* [Let's Encrypt on Nginx](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04)

***

## Update/Upgrade your server:

    sudo apt-get update
    sudo apt-get upgrade -y

## Install "Let's Encrypt" and generate certificates

    sudo apt-get -y install git bc
    sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt

### Get a certificate

    sudo service nginx stop
    cd /opt/letsencrypt
    ./letsencrypt-auto certonly --standalone
 
During the process you will be asked to specify an email, agree with Terms, and enter your Domain name.
Domain Name : enter the corresponding Domain for your server _(i.e. dev-odoo.cooplalouve.fr)_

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

    sudo nano /etc/nginx/sites-available/_your_server_here.com_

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
        ssl_certificate /etc/letsencrypt/live/_your_server_here.com_/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/_your_server_here.com_/privkey.pem;
        keepalive_timeout   60;

        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH';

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

## Bonus: Auto renewal of your "Let's Encrypt" certificates

To trigger the renewal manually : 

    /opt/letsencrypt/letsencrypt-auto renew

You can add it to the cron :
 
    sudo crontab -e

And for example add these lines at the end of the file to try to renew the certificate once a week @2.30am: 

    30 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew >> /var/log/letsencrypt/le-renew.log
    40 2 * * 1 /etc/init.d/nginx reload

Hint : to display the expiration date  

    ssl-cert-check -c /etc/letsencrypt/live/_<yourdomainnamehere>_/cert.pem 

.... check step 4 @ https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04