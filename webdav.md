In addition to serving files, WebDAV can be used to allow write access to files and folders.

# Config

Specify these keys in a [[mount path]].

|key|meaning|
|---|---|
|root|Directory that is exposed|
|read_only|true or false. If true only reading files and listing folders is possible|
|dont_overwrite|true or false. If true prohibits use of copy, move and delete. Should also restrict put [#16](https://github.com/User65k/flash_rust_ws/issues/16)|

## Example

```toml
["example.com".dav] # /dav is a WebDAV share and can be mounted as a Filesystem
root = "."
read_only = true
```