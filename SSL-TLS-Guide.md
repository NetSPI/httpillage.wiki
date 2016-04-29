By default, the httpillage server is designed to operate via SSL/TLS only when ran in production mode. This is ensured through the use of the `config.force_ssl = true` directive within the config/environments/production.rb file. This directive ensures that the session cookie is set with the `Secure` flag, and that the application leverages the `Strict-transport-security` header. This means that you will need to properly configure and setup the server to run behind a reverse proxy.

# Getting Certificates
If you already have certificates, that's great. If not, I highly recommend leveraging Let's Encrypt to generate certificates for free.

## Let's Encrypt
```
$ git clone https://github.com/letsencrypt/letsencrypt
$ cd letsencrypt
$ ./letsencrypt-auto --help
$ ./letsencrypt-auto certonly --standalone -d httpillage.nvisiumlabs.com
```

Certificates will be installed into `/etc/letsencrypt/live/httpillage.nvisiumlabs.com/`

# Configuring Nginx

# Configuring Unicorn