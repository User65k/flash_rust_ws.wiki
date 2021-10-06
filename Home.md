Welcome to the flash_rust_ws wiki!

# Configuration File

The FRWS config file is a [TOML](https://toml.io/) file consisting of a [[Server Config]] and a tree of [[virtual hosts|virtual host]] and [[mount paths|mount path]].

# Example Config

This config will
- bind on `127.0.0.1:443` using [[TLS]]
- change user and group to `www-data`
- adjust [[logging]]
- under `/doc`, serves [[authenticated|authentication]] users files from `./target/doc/`
- under `/php`, forward requests to `*.php` files to an [[FCGI]] Application while static files are served directly
- under `/py`, forward requests to a Flup application via [[FCGI]]
- under `/php-fpm`, forward requests to a PHP-FPM application via [[FCGI]]
- under `/ws`, forward [[websocket]] data to an Application binding on `127.0.0.1:1337`
- under `/dav`, allow RW file access to `/var/www/shared/` via [[webdav]]
- everything that does not match will [[serve files|static files]] from `/var/www/`


```toml
pidfile  = "/var/run/frws.pid" # Optional: Write PID to this file
# Optional: Change user after binding
user = "www-data"
group = "www-data"

# Optional: Change logging - See README for more
[log]
appenders.stdout = {kind = "console"}
root = {level = "info", appenders = ["stdout"]}

["example.com"]
ip = "127.0.0.1:443"
#validate_server_name = true # Optional: Match Host header against this vHost
dir = "/var/www/" # Optional: A mount point must match if omitted
tls.host = [{key_file = "./4kRsa.pem", cert_file = "./localhost.crt"}] # Optional: use HTTPS

["example.com".docs] # /docs/* will not go to /var/www/ but to ./target/doc/
dir = "target/doc/"
index = ["index.html"]
# Optional: Set some headers if they were not present before
header = {Referrer-Policy = "strict-origin-when-cross-origin", Feature-Policy = "microphone 'none'; geolocation 'none'"}
follow_symlinks = true # Optional: follow symlinks
auth = {type = "Digest", realm = "test", userfile = ".htdigest"}

["example.com".php] # /php/* will go to php-cgi via FastCGI
dir = "/opt/php/"
index = ["index.php"]
fcgi.sock = "127.0.0.1:9000" # TCP
fcgi.exec = ["php"] # check that the file exists and ends in .php
# Optional: If we don't want so serve everything else,
# we can limit what will be served to:
serve = ["css", "js", "png", "jpeg", "jpg"]
# PHP does not follow the CGI/1.1 spec, it needs SCRIPT_FILENAME set
# to do so:
fcgi.set_script_filename = true
# Optional: Start the FCGI App from here
fcgi.bin.path = "/usr/bin/php-cgi7.4"
fcgi.bin.environment = {PHP_FCGI_CHILDREN = "16", PHP_FCGI_MAX_REQUESTS = "10000"}
fcgi.bin.copy_environment = ["PATH", "SHELL", "USER"]

["example.com".py] # /py/* will go to flup via FastCGI
dir = "/opt/py/"
fcgi.sock = "/tmp/py.sock" # Unix Socket
# we don't check if the file actually exists. This is up to Python


["example.com".php-fpm] # /php-fpm/* will go to php-cgi via FastCGI
fcgi.sock = "/var/run/php/php7.4-fpm.sock"
fcgi.set_script_filename = true

["example.com".ws] # /ws is a websocket...
assock = "127.0.0.1:1337" # that connects to a TCP socket
forward_header = true # and forwards the HTTP header from the request

["example.com".dav] # /dav is a WebDAV share and can be mounted as a Filesystem
root = "/var/www/shared/"
```
Place the config file in one of these places:

- `./config.toml`
- `/etc/defaults/frws.toml`
