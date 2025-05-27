Odoo显示和打印的收据，主要有以下两个Qweb模板文件形成，修改或继承以下两个模板文件，可以实现自定义POS订单收据。这两个模板是前端文件，所以无法在Odoo的开发者模式的View中继承，必须使用前端代码继承。

```
order_receipt.xml
receipt_header.xml
```

https://github.com/odoo/odoo/blob/ca67a41c53f160b0fb7cf22359162a09d3ffdd57/addons/point_of_sale/static/src/app/screens/receipt_screen/receipt/order_receipt.xml

https://github.com/odoo/odoo/blob/ca67a41c53f160b0fb7cf22359162a09d3ffdd57/addons/point_of_sale/static/src/app/screens/receipt_screen/receipt/receipt_header/receipt_header.js

对于Odoo Online来说，虽然无法安装第三方模块定制，但还要有方法的，用油猴脚本理论上可以实现自定义显示和打印，毕竟Odoo打印的收据也是从网页中转换成的图片

## 厨房打印订单的模板
文件名： `order_change_receipt_template.xml`

https://github.com/odoo/odoo/blob/saas-18.2/addons/point_of_sale/static/src/app/store/order_change_receipt_template.xml