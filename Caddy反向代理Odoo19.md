# caddy配置文件
```
erp.youdomain.com {
    handle /websocket {
        reverse_proxy 127.0.0.1:8072 {
        header_up X-Real-IP {remote_host}
        # Caddy 自动处理 WebSocket 升级所需的 Upgrade/Connection Header
        }
    }

    # 设置反向代理
    reverse_proxy 127.0.0.1:8069 {
        header_up X-Real-IP {remote_host}
    }

    header Strict-Transport-Security "max-age=31536000; includeSubDomains"

    # 可选：日志记录
    log {
        output file /var/log/caddy/shiji.hogantech.net.log
    }

    # 可选：提高性能的压缩设置
    encode gzip
}
```

# Odoo配置文件
```
proxy_mode = True
workers = 8
```