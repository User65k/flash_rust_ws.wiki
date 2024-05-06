[Redirect](https://developer.mozilla.org/en-US/docs/Web/HTTP/Redirections) a client to some other place.

# Config

Specify at least the key `redirect` in a [[mount path]].

|subkey|meaning|
|---|---|
|redirect| URL to redirect to. May be absolute, with or without host or relative. The value will be set in the [Location](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Location) header|
|code|*Optional* int. Status code to return. Default: 301|
|add_req_path|*Optional* if true, add the requested path and query. Defaults to false|
