```bash
sudo apt update && sudo apt install -y \
  fcitx5 \
  fcitx5-config-qt \
  fcitx5-chinese-addons \
  fcitx5-m17n \
  fcitx5-frontend-all
```

安装完后设置为默认输入法

`im-config -n fcitx5`