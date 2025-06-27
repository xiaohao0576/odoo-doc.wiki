1. 在[Google Fonts](https://fonts.google.com/)网站，找到需要添加的字体，点击`Get Fonts -> Get embed code`,选择@import类型
1. 复制有@import的那一行，比如`@import url('https://fonts.googleapis.com/css2?family=Fasthand&display=swap');`
1. 删除掉`&display=swap`，因为&符号在XML文档中需要转义才能保存，并且Odoo报表使用wkhtmltopdf,也不需要swap模式
1. 在结尾的尖括号前面加上 `/`,否者Odoo的XML语法检测不通过。最终结果是`@import url('https://fonts.googleapis.com/css2?family=Fasthand');`
1. 在Qweb模板中添加<style>样式，一定要在<body><main><article>中添加，示例如下：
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

下图是在Odoo 17在线版中测试通过的

<img width="718" alt="image_2024-07-10_16-33-08" src="https://github.com/xiaohao0576/odoo-doc/assets/16377166/63dcfec3-10eb-4269-a3ab-57b9b9b39dd7">

官方文档： https://www.odoo.com/documentation/18.0/developer/reference/backend/reports.html#custom-fonts
