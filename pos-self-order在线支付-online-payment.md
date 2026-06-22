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
