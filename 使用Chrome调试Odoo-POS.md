# Chrome开发者工具

Odoo的POS模块是一个纯前端的网页应用，所以使用Chrome开发者工具可以很方便查看和调试POS的变量和功能


# 调试方法
打开chrome开发者工具，打开console标签，输入`window.posmodel`, posmodel其实是PosStore对象的reactive代理，里面有当前pos的所有属性和方法，并且是动态的。

# 使用举例

* 获取当前订单
`window.posmodel.getOrder()`
* 获取POS的所有模型 `window.posmodel.models`
* 获取POS中所有的商品信息`posmodel.models['product.product'].records`