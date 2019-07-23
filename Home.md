## Configuration coturn for turn server:
```
  listening-port=80
  tls-listening-port=443
  listening-ip=<local server ip>
  relay-ip=<local server ip>
  external-ip=<public server ip>
  min-port=49152
  max-port=65535
  use-auth-secret(uncomment it)
  static-auth-secret=<secret generate by `openssl rand -hex 32`>
  server-name=<your server domain>
  userdb=/usr/local/var/db/turndb
  realm=<your server domain>
  cert=<path to cert pem file>
  pkey=<path to public key pem file>
  no-stdout-log
  ne=2
```
## Install and set credential for coturn:
[Follow this link to insall](https://www.red5pro.com/docs/server/turnstun.html)