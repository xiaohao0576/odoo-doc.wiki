Qweb中，不一定总是使用xpath定位，也可以直接使用field节点，比如

```
<div name="order-label" position="after">

</div>
```

详情见源码： 

https://github.com/odoo/odoo/blob/9188766f5bab9cc7fe25e6812f9e795e5a2c212f/odoo/tools/template_inheritance.py#L71-L107