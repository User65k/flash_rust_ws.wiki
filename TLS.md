It is planned to support [rustls](https://github.com/ctz/rustls)
as well as
SChannel, OpenSSL and Secure Transport via [native-tls](https://github.com/sfackler/rust-native-tls).

For now, its just rustls.

# rustls
default

Features:
- [x] Cert per vHost / SNI
- [x] Cert per Keytype (EC, ED, RSA)
- [ ] ACME-TLS
- Supported versions `1.2`, `1.3`
- [rustls features](https://github.com/ctz/rustls#current-features)

## Config

Specify the key `tls` in a [[virtual host]].

|`tls` subkey|meaning|
|---|---|
|host|List of tables, containing `key_file` and `cert_file` of a single Key/Certificate|
|ciphersuites|*Optional* List of ciphers to offer.|
|versions|*Optional* List of versions to offer|

### Example
```toml
["example.com"]
ip = "127.0.0.1:443"
tls.host = [{key_file = "./4kRsa.pem", cert_file = "./localhost.crt"}]
```

# native-tls
blocker:
- [rust-native-tls#105](https://github.com/sfackler/rust-native-tls/issues/105)
- [rust-native-tls#163](https://github.com/sfackler/rust-native-tls/issues/163)


