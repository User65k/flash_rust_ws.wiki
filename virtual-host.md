A virtual host is used to name the server. A catch all entry can handle all requests to names not mentioned in the config file.

However, multiple vHosts can listen on the same socket if `validate_server_name` is set (for all or all but one).

A single vHost contains one or multiple [[mount paths|mount path]].
At least one vHost is required.

# Config

Every key not taken in the [[Server Config]] will be a vHost (if it has at least the subkey `ip`)

|key|meaning|
|---|---|
|ip|Socket to bind on, e.g. `127.0.0.1:8080`|
|validate_server_name|*Optional* Make sure the `Host`-Header matches the name of this Host|
|tls|*Optional* Use [[TLS]]|
|*anything else*|[[mount path]]|

Note that a mount on `/` can be specified by directly using the keys of a [[mount path]].
If you want to mount on a keyword (like `/ip`) prefix it with grave accent "`".
If you wnat to mount on something beginning with grave accent use two.

## Example

```toml
["example.com"]
ip = "127.0.0.1:443"
```