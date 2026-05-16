# caddy配置文件
```
www.mydomain.com {
    handle /websocket* {
        reverse_proxy 127.0.0.1:8072
    }

    handle {
        reverse_proxy 127.0.0.1:8069
    }

    encode gzip
}
```

# Odoo配置文件
```
proxy_mode = True
workers = 8
```