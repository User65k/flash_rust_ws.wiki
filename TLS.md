It is planned to support [rustls](https://github.com/ctz/rustls)
as well as
SChannel, OpenSSL and Secure Transport via [native-tls](https://github.com/sfackler/rust-native-tls).

For now, its just rustls.

# rustls
the default.

Features:
- [x] Cert per vHost / SNI
- [x] Cert per Keytype (EC, ED, RSA)
- [x] ACME-TLS
- Supported versions `1.2`, `1.3`
- [rustls features](https://github.com/ctz/rustls#current-features)

## Config

Specify the key `tls` in a [[virtual host]].

|`tls` subkey|meaning|
|---|---|
|host.Files     | List of tables, containing `key` and `cert` of a single Key/Certificate|
|ciphersuites   | *Optional* List of ciphers to offer.|
|versions       | *Optional* List of versions to offer|
|host.ACME      | ACME config. See below|

**Note**: Only `host.Files` OR `host.ACME` can be used!

|`ACME` subkey|meaning|
|---|---|
|uri        | URI of ACME Provider
|cache_dir  | Directory to store credentials in. The obtained Certificate and its key is stored in it.
|contact    | List of contact information to send to the ACME provider
|dns_names  | *Optional* List of DNS names to request. If ommited the vHost name is used|


### Example
```toml
[internal_server]
ip = "0.0.0.0:8443"
tls.host.Files = [{key = "./4kRsa.pem", cert = "./localhost.crt"}]

["example.com"]
ip = "0.0.0.0:443"
validate_server_name = true
tls.host.ACME = {uri="https://acme-staging-v02.api.letsencrypt.org/directory",cache_dir="/tmp",contact=["mailto:admin@example.com"]}
```

# native-tls
blocker:
- [rust-native-tls#105](https://github.com/sfackler/rust-native-tls/issues/105)
- [rust-native-tls#163](https://github.com/sfackler/rust-native-tls/issues/163)


