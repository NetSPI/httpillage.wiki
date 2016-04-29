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
Install Nginx and utilize the following configuration file. This will automatically redirect plaintext HTTP requests to use TLS. This configuration utilizes strong TLS ciphers for TLSv1.1 and TLSv1.2, which should earn an A+ on [ssllabs.com](ssllabs.com)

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

After updating the configuration, restart nginx: `sudo service nginx restart`

# Configuring Unicorn
Create the following script in `/etc/init.d/unicorn_httpillage`. This will be used to start the server. Once the following script is in place you can start unicorn by executing `sudo /etc/init.d/unicorn_httpillage start`

```
#!/bin/sh

### BEGIN INIT INFO
# Provides:          unicorn
# Required-Start:    $all
# Required-Stop:     $all
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: starts the unicorn app server
# Description:       starts unicorn using start-stop-daemon
### END INIT INFO

set -e

USAGE="Usage: $0 <start|stop|restart|upgrade|rotate|force-stop>"

# app settings
USER="ubuntu"
APP_NAME="httpillage"
APP_ROOT="/home/$USER/$APP_NAME/server"
ENV="production"

# environment settings
PATH="/home/$USER/.rbenv/shims:/home/$USER/.rbenv/bin:$PATH"
CMD="cd $APP_ROOT && bundle exec unicorn -c config/unicorn.rb -E $ENV -D"
PID="$APP_ROOT/tmp/pids/unicorn.pid"
OLD_PID="$PID.oldbin"

# make sure the app exists
cd $APP_ROOT || exit 1

sig () {
  test -s "$PID" && kill -$1 `cat $PID`
}

oldsig () {
  test -s $OLD_PID && kill -$1 `cat $OLD_PID`
}

case $1 in
  start)
    sig 0 && echo >&2 "Already running" && exit 0
    echo "Starting $APP_NAME"
    su - $USER -c "$CMD"
    ;;
  stop)
    echo "Stopping $APP_NAME"
    sig QUIT && exit 0
    echo >&2 "Not running"
    ;;
  force-stop)
    echo "Force stopping $APP_NAME"
    sig TERM && exit 0
    echo >&2 "Not running"
    ;;
  restart|reload|upgrade)
    sig USR2 && echo "reloaded $APP_NAME" && exit 0
    echo >&2 "Couldn't reload, starting '$CMD' instead"
    $CMD
    ;;
  rotate)
    sig USR1 && echo rotated logs OK && exit 0
    echo >&2 "Couldn't rotate logs" && exit 1
    ;;
  *)
    echo >&2 $USAGE
    exit 1
    ;;
esac
```

# Configuring Burp
At this point you should be able to access your httpillage instance via SSL/TLS. Depending on your certificate, Burp may complain when trying to send data to the httpillage server. If you look in ` Extender -> httpillage -> Errors ` you'll see a warning about `PKIX Path Building Failed`. This means that the certificate is not trusted by Burp, and as such, it needs to be installed manually into Java's truststore. This can be accomplished as follows:

1. Open the site in firefox, click on the certificate, then click `more information`.
2. Under the `security` tab, click `view certificate`.
3. Under the `general` tab, click the root CA certificate and then click `export`.
4. Save the file as a `DER` file.

You will now leverage the `keytool` utility to import the certificate into Java's keystore.

1. Find the location of the proper `cacerts` file. On OS X mine was `/Library/Java/JavaVirtualMachines/jdk1.8.0_91.jdk/Contents/Home/jre/lib/security/cacerts`
2. `sudo keytool -import -alias DSTRootCAX3 -keystore /Library/Java/JavaVirtualMachines/jdk1.8.0_91.jdk/Contents/Home/jre/lib/security/cacerts -file DSTRootCAX3`
3. Restart your computer.

Things should work fine now!
