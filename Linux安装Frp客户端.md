## 下载Frp客户端程序
https://github.com/fatedier/frp/releases

把`frpc`程序放到 `/usr/local/bin`目录下

## 设置frpc文件运行权限
`sudo chmod +x /usr/local/bin/frpc`

## 准备配置文件

创建`/etc/frp/frpc.toml`,内容如下
```
serverAddr = "103.222.333.99"
serverPort = 7000
auth.method = "token"
auth.token = "Frps@Password"

[[proxies]]
name = "client-ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 31020
```

## 创建systemd服务
`$ sudo vim /etc/systemd/system/frpc.service`

```
[Unit]
Description = Frp Client
After = network.target syslog.target
Wants = network.target

[Service]
Type = simple
Restart=always
RestartSec=5s
ExecStart = /usr/local/bin/frpc -c /etc/frp/frpc.toml

[Install]
WantedBy = multi-user.target
```
## 设置开机自启动
`sudo systemctl enable frpc`

## 使用 systemd 命令管理 frpc 服务
```
# 启动frp
sudo systemctl start frpc
# 停止frp
sudo systemctl stop frpc
# 重启frp
sudo systemctl restart frpc
# 查看frp状态
sudo systemctl status frpc
```

参考文档： https://gofrp.org/zh-cn/docs/setup/systemd/