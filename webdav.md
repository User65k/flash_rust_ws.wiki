In addition to serving files, WebDAV can be used to allow write access to files and folders.

# Config

Specify these keys in a [[mount path]].

|key|meaning|
|---|---|
|dav|Directory that is exposed|
|read_only|true or false. If true only reading files and listing folders is possible|
|dont_overwrite|true or false. If true prohibits the use of delete and copy, move and put can only target new files|
|follow_symlinks|true or false. If true allows symlinks in the request path. If false (default) all resolved files are [canonicalized](https://doc.rust-lang.org/nightly/std/fs/fn.canonicalize.html) and compared against the canonicalized form of "dav" |

## Example

```toml
["example.com".dav] # /dav is a WebDAV share and can be mounted as a Filesystem
dav = "."
read_only = true
```