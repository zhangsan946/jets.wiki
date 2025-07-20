Welcome to the jets wiki!

Jets targets to the client side usage scenarios, not for the server side. It is built with Rust and gonna to have unified user experience across all the platforms: Windows, Linux, MacOS, Android, iOS.

Jets is fully compatible with [xray](https://xtls.github.io/config/) and [v2ray](https://www.v2fly.org/config/overview.html), which means it can directly read xray/v2ray's existing config file. But it currently only supports a small portion of their existing features. For the features that has been implemented, please refer to **Features** section on [README.md](https://github.com/zhangsan946/jets/blob/main/README.md#features).

In additional:

1. Log level can either be set in config file `log -> loglevel` or overwitten with `RUST_LOG` environment variable. It supports module-granularity level config, refer to https://docs.rs/env_logger/latest/env_logger/#enabling-logging for details. e.g. `jets=trace,info`.

2. Set environment variable of `JETS_RESOURCES_DIR` if `geoip.dat` and `geosite.dat` is put in a seperate folder rather then the current working directory.

3. To export tls key material for wireshark analysis, set environment variable of `SSLKEYLOGFILE`. Refer to https://wiki.wireshark.org/TLS for details.

4. Supports DNS inbound. When set, jets can be used as a DNS server and to resolve incoming DNS query. Refer to https://xtls.github.io/config/dns.html for the DNS configuration. An example of setting up a local DNS server:

    ```
    {
      "inbounds": [
        {
          "listen": "127.0.0.1",
          "port": 53,
          "protocol": "dns",
          "tag": "dns-in"
        }
      ]
    }
    ```
5. Supports TUN inbound. An example of creating a tun interface with name `wintun`, ip `198.18.0.2/24` and gateway `198.18.0.1`:

    ```
    {
      "inbounds": [
        {
          "listen": "",
          "port": 0,
          "protocol": "tun",
          "settings": {
            "name": "wintun",
            "address": "198.18.0.2/24",
            "destination": "198.18.0.1"
          },
          "streamSettings": {},
          "tag": "tun-in",
          "sniffing": {
      	    "enabled": true,
      	    "destOverride": ["http", "tls"]
          }
        }
      ]
    }
    ```

    It also supports to intercept the specific DNS requests(to some ip:port address) sent through the tun interface and use the build-in DNS capability to handle the DNS query and response. For example, to intercept the DNS requests to `1.1.1.1:53`:
    
    ```
    "settings": {
       "name": "wintun",
       "address": "198.18.0.2/24",
       "destination": "198.18.0.1",
       "interceptDns": {
         "address": "1.1.1.1",
         "port": "53"
       }
    },
    ```
