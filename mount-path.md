One or more mount paths can be in one [[virtual host]].

A mount holds a specific use case [[static files]], [[FCGI]], a [[websocket]], ...
on a particular HTTP path on the server.

# Config

Depends on the specific use case.
The following keys are always available:

|key||
|---|---|
|header| *Optional* add default header to a response. A header will be only set if it is not already set.|
|auth| *Optional* Require user [[authentication]] from the client|

## Example

```toml
[server.mnt]
dir = "target"  # Use case: static files
# Optional: Set some headers if they were not present before
header = {Referrer-Policy = "strict-origin-when-cross-origin", Feature-Policy = "microphone 'none'; geolocation 'none'"}
auth = {type = "Digest", realm = "test", userfile = ".htdigest"}
```