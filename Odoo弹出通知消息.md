# 内置客户端动作
`display_notification`是Odoo内置的客户端动作，可用于向客户端Web页面发送通知消息。[查看源码](https://github.com/odoo/odoo/blob/9be0c5348bfeb338bcba95b2a9c01e0d7dd14306/addons/web/static/src/webclient/actions/client_actions.js#L12)

## 使用举例
在Odoo源码搜索`'tag': 'display_notification'`,可以找到很多现成的用例,[点击查看](https://github.com/odoo/odoo/blob/9be0c5348bfeb338bcba95b2a9c01e0d7dd14306/addons/mass_mailing/wizard/mailing_contact_import.py#L20)

## 其它常用的内置客户端动作
`reload`
`soft_reload`
`reload_context`

## 搜索所有内置的客户端动作
在源码的`*.js`文件中，搜索`registry.category("actions").add("`

## 教学视频
https://www.youtube.com/watch?v=naD0ybcE_pc
