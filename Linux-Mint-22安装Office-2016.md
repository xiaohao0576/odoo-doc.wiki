```bash
sudo apt install -y playonlinux winbind
```

## 下载Office 2016安装包
必须是微软在2015年发布的原始安装包
```
400822373c99182a558dc4ea4cc7f700  en_office_professional_plus_2016_x86_x64_dvd_6962141.iso
文件大小2.25GB

96b5f9934ff532f51495f1d7fc587168  cn_office_professional_plus_2016_x86_x64_dvd_6969182.iso
文件大小2.41GB
```

安装脚本： Microsoft Office 2016 (method B)

https://www.playonlinux.com/en/app-4203-Microsoft_Office_2016_method_B.html#google_vignette

安装的时候，选择 “Use a setupfile in my computer”

挂载安装盘ISO,选择`setup32.exe`

点击下一步，直到安装完成

安装后，需要激活，可以在淘宝购买激活码

## 柬埔寨语言支持
需要额外安装Khmer Unicode 2.0.1, 下载地址 https://www.nssf.gov.kh/download/khmer-unicode-installer-for-window-2/

```
16c9afca9b51a1e96521e7a04cc92a97  KhmerUnicode2.0.1.rar
```

### 安装步骤如下：
在PlayOnLinux主界面中：
1. 选择已安装的Office 2016
1. 点击"Configure"（配置）按钮
1. 在配置窗口中选择"Miscellaneous"（杂项）标签
1. 点击"Run a .exe file in this virtual drive"（在此虚拟驱动器中运行.exe文件）
1. 然后浏览并选择解压后的`KhmerUnicode2.0.1.exe`

参考安装视频： https://www.youtube.com/watch?v=7aOMLWgATUk

### 安装额外的字体
1. 在Wine配置窗口中浏览到 C:\Windows\Fonts
1. 将字体文件复制到这个目录