By default, the httpillage server is designed to operate via SSL/TLS only when ran in production mode. This is ensured through the use of the `config.force_ssl = true` directive within the config/environments/production.rb file. This directive ensures that the session cookie is set with the `Secure` flag, and that the application leverages the `Strict-transport-security` header. This means that you will need to properly configure and setup the server to run behind a reverse proxy.

# Getting Certificates
If you already have certificates, that's great. If not, I highly recommend leveraging Let's Encrypt to generate certificates for free.

## Let's Encrypt
```
$ git clone https://github.com/letsencrypt/letsencrypt
$ cd letsencrypt
$ ./letsencrypt-auto --help
$ ./letsencrypt-auto certonly --standalone -d httpillage.nvisiumlabs.com
$ openssl dhparam -out dhparams.pem 2048
```

Certificates will be installed into `/etc/letsencrypt/live/httpillage.nvisiumlabs.com/` as well as strong Diffie-Hellman parameters to prevent potential LogJam attacks.

# Configuring Nginx
Install Nginx and utilize the following configuration file. This will automatically redirect plaintext HTTP requests to use TLS. 

```
upstream app {
    # Path to Unicorn SOCK file, as defined previously
    server unix:/home/ubuntu/httpillage/server/tmp/sockets/unicorn.sock fail_timeout=0;
}

server {
    listen 80;
    server_name httpillage.nvisiumlabs.com;
    return 301 https://$server_name$request_uri?;
}

server {
    listen 443 ssl;
    server_name httpillage.nvisiumlabs.com;

    root /home/ubuntu/httpillage/server/public;
    ssl_protocols TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;
    ssl_dhparam /etc/letsencrypt/dhparams.pem;

    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDH$

    ssl_certificate /etc/letsencrypt/live/httpillage.nvisiumlabs.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/httpillage.nvisiumlabs.com/privkey.pem;

    try_files $uri/index.html $uri @app;

    location @app {
        proxy_pass http://app;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 4G;
    keepalive_timeout 10;
}
```
# Configuring Unicorn