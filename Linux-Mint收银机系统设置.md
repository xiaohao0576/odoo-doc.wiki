# 操作系统设置
1. 电源管理，关闭自动休眠
1. 关系屏幕保护程序
1. 开启开机自动登陆
1. 启用简体中文输入法
1. 安装简体中文语言包
1. 设置按开机按钮时，询问关机
1. 在`/etc/hosts`中添加`127.0.0.1    localhost.ip.hogantech.net`
1. 设置keyring密码为空
1. 设置root账号的密码
1. 安装`socat`软件，用于临时反弹远程shell连接

# 收银机硬件检查项
1. 看双屏幕是否都能正常显示，没有有黑屏和闪屏的情况
1. 测试主屏幕的触摸屏点击是否准确，是否有位移
1. 测试使用触摸屏是否能双击打开桌面的图标
1. 测试收银机的无线网卡是否能正常识别，是否能连接Wifi
1. 测试收银机的喇叭是否正常发声
1. 测试内置热敏打印机是否能正确识别为USB设备

# 安装软件
1. 安装anydesk远程控制
1. 安装最新Chrome浏览器，放到桌面快捷方式
1. 安装Telegram到桌面
1. 安装微信到桌面
1. 安装epos程序

# 克隆之前的系统清理工作
1. 清除Chrome浏览器的历史浏览器记录
1. 删除anydesk的ID，删除命令如下
```
sudo systemctl stop anydesk.service
sudo rm -fr /etc/anydesk/
sudo rm -fr /home/pos/.anydesk/
# 在克隆之前，不要再手动启动anydesk了
```