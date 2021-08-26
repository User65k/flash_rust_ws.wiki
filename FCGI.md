Is done using https://github.com/User65k/async-fcgi.

# Config

Specify the key `fcgi` in a [[mount path]]. You can also add the entries to serve [[static files]].

|`fcgi` subkey|meaning|
|---|---|
|sock|Socket to connect to, e.g. `127.0.0.1:9000` or `/var/run/php/php7.4-fpm.sock`|
|exec|*Optional* Array of file types to send to the FCGI App, e.g. `["php"]`. This also **enables checking if the file does even exist**.|
|set_script_filename|*Optional* if `true` sets `SCRIPT_FILENAME` that is needed by PHP, but not part of the FCGI Spec|
|set_request_uri|*Optional* if `true` sets `REQUEST_URI` to the path of the clients request (not part of the FCGI Spec)|
|timeout|*Optional* max. seconds to wait for an answer. Defaults to 20. 0 means no timeout|
|bin|*Optional* Start the FCGI Application, see below|

|`fcgi.bin` subkey|meaning|
|---|---|
|path|Path of binary to start|
|wdir|*Optional* directory to change the working directory to|
|environment|*Optional* Map of variables to set|
|copy_environment|*Optional* Array of variable to keep|

## Example

```toml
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
fcgi.script_filename = true
# Optional: Start the FCGI App from here
fcgi.bin.path = "/usr/bin/php-cgi7.4"
fcgi.bin.environment = {PHP_FCGI_CHILDREN = "16", PHP_FCGI_MAX_REQUESTS = "10000"}
fcgi.bin.copy_environment = ["PATH", "SHELL", "USER"]
```