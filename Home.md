Welcome to the jets wiki!

Jets targets to the client side usage scenarios, not for the server side. It is built with Rust and gonna to have unified user experience across all the platforms: Windows, Linux, MacOS, Android, iOS.

Jest is fully compatible with [xray](https://xtls.github.io/config/) and [v2ray](https://www.v2fly.org/config/overview.html), which means it can directly read xray/v2ray's existing config file. But it currently only supports a small portion of their existing features. For the features that has been implemented, please refer to **Features** section on [README.md](https://github.com/zhangsan946/jets/blob/main/README.md#features).

In additional:

1. log level can either be set in config file `log -> loglevel` or overwitten with `RUST_LOG` environment variable. It supports module-granularity level config, refer to https://docs.rs/env_logger/latest/env_logger/#enabling-logging for details.

2. Set environment variable of `JETS_RESOURCES_DIR` if `geoip.dat` and `geosite.dat` is put in a seperate folder rather then the current working directory.

3. To export tls key material for wireshark analysis, set environment variable of `SSLKEYLOGFILE`. Refer to https://wiki.wireshark.org/TLS for details.

4. The json config for a TUN inbound:
  ```
  {
    "inbounds": [
      {
        "listen": "",
        "port": 0,
        "protocol": "tun",
        "settings": {
          "name": "tun name",
      	"address": "198.18.0.2/24",
      	"destination": "198.18.0.1"
        },
        "streamSettings": {},
        "tag": "tag name",
        "sniffing": {
      	"enabled": true,
      	"destOverride": ["http", "tls"]
        }
      }
    ]
  }
  ```
