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

里面有一个参数`transaction_route` ,作用是 The route to call to create the transaction.

所有可以配置的参数如下：
```xml
        <form t-if="payment_methods_sudo or tokens_sudo" id="o_payment_form"
              class="o_payment_form"
              t-att-data-mode="mode"
              t-att-data-reference-prefix="reference_prefix"
              t-att-data-amount="amount"
              t-att-data-currency-id="currency and currency.id"
              t-att-data-partner-id="partner_id"
              t-att-data-transaction-route="transaction_route"
              t-att-data-assign-token-route="assign_token_route"
              t-att-data-landing-route="landing_route"
              t-att-data-access-token="access_token"
        >
```

## payment_form.js
文件位置 ： `addons/payment/static/src/interactions/payment_form.js`

作用： 这个js文件，处理前端所有的用户交互和支付逻辑

## 后端_send_api_request函数
和第三方支付网状的交互，最终都会通过 `_send_api_request`来发出

文件位置 `addons/payment/models/payment_provider.py`

搜索关键字： `def _send_api_request(`

## payment provider需要重写的函数
### 真正“必须有”的实现（最小可用）

交易状态落库函数
你必须在 provider 的 transaction 继承里实现 _apply_updates，把 ABA 返回状态映射到 Odoo 的 pending/done/cancel/error。
参考基类在 payment_transaction.py

外部回调入口
你必须有 provider controller 路由接收 ABA 回调/通知，并调用 transaction._process(provider_code, payment_data)。
否则异步通知无法进系统，订单无法自动完成。
参考框架入口在 payment_transaction.py

发起支付的入口（二选一，取决于方案）

Redirect/KHQR/Hosted Checkout 方案：
你必须实现 _get_specific_rendering_values，并提供 redirect form template（含 action + hidden fields），让前端 submit 后跳转到 ABA。
Direct API 方案：
你必须实现 _send_payment_request（或 direct 流相关逻辑），在后端发起网关请求。
### 基于 _send_api_request 看，通常也必须重写的函数
这些是“你一旦调用 _send_api_request，基本就要实现”的：

_build_request_url
默认返回空字符串，实际一定要重写。

_build_request_headers
多数网关都需要签名、Content-Type、API key 等，通常必须重写。

_build_request_auth
如果 ABA 用 Basic/Auth tuple，这个要重写；如果全在 header，可不重写。

_parse_response_content
默认按 JSON 解析；如果 ABA 返回结构特殊，必须重写。

_parse_response_error
为了给用户/日志可读错误，通常要重写。

这些都在 payment_provider.py

### 高概率还要重写（不写容易出问题）

_extract_reference
如果 ABA 回调里的参考号字段不是 reference，需要重写提取逻辑。
位置在 payment_transaction.py

_extract_amount_data
成功状态下 Odoo 会做金额校验，不实现会导致校验异常或失败。
位置在 payment_transaction.py

_get_specific_processing_values
如果前端 direct flow 需要 client_secret、payment_intent_id、checkout_token 等，通常要重写。
位置在 payment_transaction.py

_extract_token_values
如果要支持绑卡/tokenization 才需要。
 
