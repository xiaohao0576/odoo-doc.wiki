
如果Odoo使用的是One APP Free Plan， 右上角也会显示Odoo Studio的图标，如果不小心点击到，就会变成需要付费的版本。

如果是普通用户，非管理员，右上角默认也是不显示Odoo Studio的图标的，下面的操作是要针对管理员也不显示这个按钮。


相关的源文件： `web_enterprise/static/src/webclient/promote_studio/promote_studio_systray_item.js`

修改的代码行：`isDisplayed: () => user.isSystem,`

修改后的代码： `isDisplayed: () => false,`


可以按上面的思路，做成一个importable module，上传安装到Odoo SaaS版本

[hide_studio_promotion.zip](https://github.com/user-attachments/files/34564673/hide_studio_promotion.zip)