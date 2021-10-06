Logging defaults to log on STDERR (if not started by [[systemd]]):

- `flash_rust_ws::config` Warn (Configuration parsing)
- `flash_rust_ws::dispatch` Warn (Request resolving)
- `flash_rust_ws` Warn (This server)
- `hyper` Warn (Low level HTTP server)
- `async_fcgi` Warn (FastCGI)
- `flash_rust_ws::transport::tls` Warn (TLS)
- `rustls` Warn (Low level TLS)
- `async_acme` Warn (ACME)

# Settings via Enviroment Variable

The variable `RUST_LOG` can be used to change `flash_rust_ws`, `hyper`and `async_fcgi` to one of the values:
- `debug`
- `info`
- `trace`

These settings will be overridden by settings present in the config file (once the config file is parsed).

# Settings via Config File
See [log4rs](https://docs.rs/log4rs/0.12.0/log4rs/) and its [patterns](https://docs.rs/log4rs/0.12.0/log4rs/encode/pattern/index.html).

There are preconfigured appenders that can be used without defining them:
- `stderr` logs to STDERR with pattern `{d(%Y-%m-%d %H:%M:%S %Z)(utc)} {h({l})} {t} - {m}{n}`
- `stdout` logs to STDOUT with pattern `{d(%Y-%m-%d %H:%M:%S %Z)(utc)} {h({l})} {t} - {m}{n}`
- `journal` (only UNIX) log to [journald](./systemd#journal)

## Logging Example

- Log all requests to `./requests.log` (Level info for `flash_rust_ws::dispatch`)
- Log everything else as usual

```toml
# Log warnings+ to STDERR (default)
log.appenders.stderr = {kind = "console", target="stderr", encoder={pattern = "{d} {l} {t} - {m}{n}"}}
log.root = {level = "warn", appenders = ["stderr"]}
# Log info+ of class "flash_rust_ws::dispatch" to "./requests.log"
log.appenders.requests = {kind = "file", path = "./requests.log", append=true, encoder={pattern = "{d} {m}{n}"}}
log.loggers."flash_rust_ws::dispatch" = {level = "info",appenders = ["requests"],additive = false}
```
or
```toml
# Log warnings+ to STDERR (default)
[log.appenders.stderr]  # create an appender named "stderr"
kind = "console"  # ... that logs to the console
target = "stderr"  # ... on stderr (not out)
encoder = {pattern = "{d} {l} {t} - {m}{n}"}

[log.root]
level = "warn"
appenders = ["stderr"]  # use the appender from above

# Log info+ of class "flash_rust_ws::dispatch" to "./requests.log"
[log.appenders.requests]  # create an appender named "requests"
kind = "file"  # ... that logs to a file
path = "./requests.log"
append = true  # do not overwrite the file
encoder = {pattern = "{d} {m}{n}"}

[log.loggers."flash_rust_ws::dispatch"]  # create an addtional logger for the class "flash_rust_ws::dispatch"
level = "info"
appenders = ["requests"]
additive = false  # do NOT also use the root logger
```