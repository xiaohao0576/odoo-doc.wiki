## 支付页面的触发点
在pos self order的CartPage页面，当用户点击Pay按钮，会执行`await this.selfOrder.confirmOrder();`

在`addons/pos_self_order/static/src/app/services/self_order_service.js`文件中，如果条件符合，最终会执行 `this.router.navigate("payment");`

用户的界面会切换到 `PaymentPage`， 源码： `addons/pos_self_order/static/src/app/pages/payment_page/payment_page.xml`

## PaymentPage页面分析
* 在`onMounted`的时候，如果当前仅有一个在线支付方式，就不需要用户手动选择了，页面直接会帮用户执行`selectMethod`函数，里面包含了`this.startPayment();`语句
* `async startPayment()`这个js函数，会被继承重写，最重要的一个是在`addons/pos_online_payment_self_order/static/src/app/pages/payment_page/payment_page.js`文件中， 还有几个重写是在支付方式模块中

## pos_online_payment_self_order模块的startPayment函数
文件路径： `addons/pos_online_payment_self_order/static/src/app/pages/payment_page/payment_page.js`

如果是mobile手机下单模式，最终会执行`this.checkAndOpenPaymentPage(order);`

首先会使用`getOnlinePaymentUrl`获取支付url,再在当前的窗口打开这个url。

```javascript
const onlinePaymentUrl = this.selfOrder.getOnlinePaymentUrl(order, true);
window.open(onlinePaymentUrl, "_self");
```
## getOnlinePaymentUrl函数分析
文件位置： `addons/pos_online_payment_self_order/static/src/app/services/self_order_service.js`

源码如下：
```javascript
    getOnlinePaymentUrl(
        { id: order_id, access_token: order_access_token, config_id: order_pos_config_id },
        exitRoute = true
    ) {
        const baseUrl = session.base_url;
        const order = this.currentOrder;
        let exitRouteUrl = baseUrl;

        if (exitRoute) {
            let table = "";
            exitRouteUrl += `/pos-self/${order_pos_config_id.id}`;

            if (this.config.self_ordering_pay_after === "each") {
                exitRouteUrl += `/confirmation/${order.access_token}/order`;
            }

            if (this.currentTable) {
                table = `&table_identifier=${this.currentTable.identifier}`;
            }

            exitRouteUrl += `?access_token=${this.access_token}${table}`;
        }

        const exit = encodeURIComponent(exitRouteUrl);
        return `${baseUrl}/pos/pay/${order_id}?access_token=${order_access_token}&exit_route=${exit}`;
    },
```

## 跳转到pos支付页面
搜索关键词：`def pos_order_pay(self, pos_order_id, access_token=None, exit_route=None):`

文件路径： `addons/pos_online_payment/controllers/payment_portal.py`

这个web controller正常情况下，会返回 The rendered payment form

基本逻辑是，根据订单信息组合成一个`rendering_context`，最后调用`request.render('pos_online_payment.pay', rendering_context)`返回payment form

## pos_online_payment.pay视图
文件位置： `addons/pos_online_payment/views/payment_portal_templates.xml` 

这是一个qWeb xml视图，里面包含了odoo支付页面，里面最重要的一行代码是`<t t-call="payment.form" />`

## 分析payment.form
全文搜索关键字: `id="payment.form"`

文件位置： `addons/payment/views/payment_form_templates.xml`

这是一个可以根据传入的参数去配置的qWeb form

