
# Config

Specify at least the key `forward` in a [[mount path]].

|subkey|meaning|
|---|---|
|forward| URL of the upstream server. `proto://target_server/path`|
|add_forwarded_header|*Optional* bool. If true (default) add the [Forwarded Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded) on the way to the upstream server. All existing IPs will be added separated by comma. `host` will be the servername used in the request. If false, the header will be removed if present|
|add_via_header_to_server|*Optional* Name to insert into the [Via Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Via) sent to the upstream server. All existing Via headers will be added separated by comma. If not specified, the header will be removed if present|
|add_via_header_to_client|*Optional* Name to insert into the [Via Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Via) sent back to the requestor. All existing Via headers will be added separated by comma. If not specified, the header will be removed if present|

## Examples

Forward requests from `/stuff/` to `http://upstream/folder/`.
- `/stuff/test?abc` -> `http://upstream/folder/test?abc`
- `/stuff/a/b/c` -> `http://upstream/folder/a/b/c`

```toml
["example.com".stuff] # /stuff/* will go to http://upstream/folder/*
forward = "http://upstream/folder/"
```
