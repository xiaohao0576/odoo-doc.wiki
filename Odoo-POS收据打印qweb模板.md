从Odoo 19.3之后， POS模块的收据qWeb xml，可以同时在后端和前端使用

关键文件是： addons/point_of_sale/static/src/app/utils/convert_python_template.js

以后让AI帮忙修改POS收银小票的qWeb时，需要注意以下事项

* 先阅读文件： addons/point_of_sale/static/src/app/utils/convert_python_template.js ,注意哪些qWeb指令才是前端和后端都合法的语法
* 使用后端和前端通用的qWeb语法，通过继承扩展的方式，去修改现有的收据模板
* qWeb模板中用到的数据，需要分别在前端js和后端python中都实现一次。
* 前端的数据生成入口在： addons/point_of_sale/static/src/app/utils/printer/generate_printer_data.js
* 后端的数据生成入口在： addons/point_of_sale/receipt/pos_order_receipt.py