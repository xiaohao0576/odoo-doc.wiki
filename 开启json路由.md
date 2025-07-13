从Odoo 18开始，把网址中的odoo修改为json，就可以得到当前页面的json数据，但这个功能默认没有打开，需要通过添加系统参数才能打开

https://github.com/odoo/odoo/commit/321213f5a4e72b15a1d8c1753432d4207197f8ed


在系统参数中，设置`web.json.enabled`为`True`即可