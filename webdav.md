In addition to serving files, WebDAV can be used to allow write access to files and folders.

# Config

Specify these keys in a [[mount path]].

|key|meaning|
|---|---|
|root|Directory that is exposed|
|read_only|true or false. If true only reading files and listing folders is possible|

## Example

```toml
["example.com".dav] # /dav is a WebDAV share and can be mounted as a Filesystem
root = "."
read_only = true
```