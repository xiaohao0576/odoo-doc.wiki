1. 在[Google Fonts](https://fonts.google.com/)网站，找到需要添加的字体，点击`Get Fonts -> Get embed code`,选择@import类型
1. 复制有@import的那一行，比如`@import url('https://fonts.googleapis.com/css2?family=Fasthand&display=swap');`
1. 删除掉`&display=swap`，因为&符号在XML文档中需要转义才能保存，并且Odoo报表使用wkhtmltopdf,也不需要swap模式
1. 在结尾的尖括号前面加上 `/`,否者Odoo的XML语法检测不通过。最终结果是`@import url('https://fonts.googleapis.com/css2?family=Fasthand');`
1. 在Qweb模板中添加<style>样式，一定要在`class="article"`的html元素中添加，示例如下：
```
<t t-name="web.basic_layout">
        <t t-call="web.html_container">
            <t t-if="not o" t-set="o" t-value="doc"/>
            <div class="article" t-att-data-oe-model="o and o._name" t-att-data-oe-id="o and o.id" t-att-data-oe-lang="o and o.env.context.get('lang')">
                
<style>
@import url('https://fonts.googleapis.com/css2?family=Fasthand');

.my-style {
  font-family: "Fasthand", cursive;
  font-weight: 400;
  font-style: normal;
}
</style>
     <t t-out="0"/>
            </div>
        </t>
    </t>
```

下图是在Odoo 18在线版中测试通过的

![Screenshot 2025-06-28 02 34 59](https://github.com/user-attachments/assets/8bf7058c-e06a-47df-8daf-42e203a7aae3)


官方文档： https://www.odoo.com/documentation/18.0/developer/reference/backend/reports.html#custom-fonts

## 为什么需要 class="article" ？
因为odoo在向wkhtmltopdf发送html前，会调用`_prepare_html`方法，只取出`class="article"`元素中的内容，然后使用`web.minimal_layout`重新生成html文件，最后再发给wkhtmltopdf渲染，所以放到article之外的内容，都不会被发送到wkhtmltopdf

参考源码： https://github.com/odoo/odoo/blob/6ba8d4944d5fe988746a1c640b34bf053c50ca5b/odoo/addons/base/models/ir_actions_report.py#L410


## 注意事项
* 实际使用中，可以自己写layout，或者使用继承的方式重写web.basic_layout，不建议直接在basic_layout中修改
