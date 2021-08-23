The FRWS config file is a [TOML](https://toml.io/) file consisting of a global part and a tree of [[virtual hosts|virtual host]] and [[mount paths|mount path]].

It needs to be placed in one of these places:

- `./config.toml`
- `/etc/defaults/frws.toml`

|key||
|---|---|
|pidfile|Write PID to this file|
|user | Optional: Change user after binding. Use [[systemd]] instead if possible|
|group | Optional: Change group after binding. Use [[systemd]] instead if possible|
|log| [[logging]] |
|*anything else*|[[virtual host]]|