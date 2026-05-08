

# 需求概述
我需要重写Odoo POS pos_order_change_receipt模板，实现中餐的一菜一切功能。在你帮我写代码之前，我要给你列出相关的文件，让你先学习和了解现有的代码和功能。
然后我会详细说一下我的需求，并给出实现思路。最后你再去写代码

# Qweb XML代码

## 下面几个xml文件，是odoo 19.2版本后，关于厨房小票的打印模板，你阅读一下。主要关注一下文档的结构，语法，还有文件中使用的有效变量

addons/point_of_sale/receipt/pos_order_change_receipt.xml
addons/pos_restaurant/receipt/pos_order_change_receipt.xml
addons/pos_self_order/receipt/pos_order_change_receipt.xml

## css样式文件

在 addons/point_of_sale/receipt/pos_receipt_common.xml 文件中，有一个 point_of_sale.pos_order_receipt_style 模板，这里面是qWeb中能够使用的css样式

## 语法规则限制

由于qWeb语法，原本是在后端用python去解析的，现在要发到POS前端用JS去解析，所以会有一些限制，你可以在这个文件中查看具体的情况
addons/point_of_sale/static/src/app/utils/convert_python_template.js

## qWeb中能够使用的数据

在 addons/point_of_sale/static/src/app/utils/printer/generate_printer_data.js 文件中，有一个generatePreparationData 函数，里面有关于Qweb中能够使用的数据说明

addons/pos_restaurant/static/src/app/utils/printer/generate_printer_data.js 文件里面补充了一个新的数据， extraData.table_name

# 前端JS打印流程

在 addons/point_of_sale/static/src/app/services/pos_ticket_printer_service.js 文件中，你阅读async printOrderChanges函数，能了解到打印流程

# 需求说明
对于中餐，后厨要求“一菜一切”，意思是打印出的小票的每一道菜，都要切成单独的一张小票，小票上面除了有菜名，数量，还需要有桌号，下单时间信息。

Odoo POS现在没有这个功能，所以我需要在Qweb中插入特定格式的切割线，然后我改造了热敏打印机的驱动程序，遇到这种切割线，就会执行切纸动作。

## Qweb中的切割线
在Qweb的XML中，插入以下代码，打印机收到后就能在切割线位置去做切纸
```
<div style="margin: 3px 0;">
   <div style="width: 100%; height: 3px; background: #000;"></div>
</div>
```

打印机驱动中，已经处理好了切割后的进纸量。也已经处理好的尾部切割后的空白纸，不会打印无意义的空白纸张。

## 现实思路
1. 在Odoo后台中，创建一个 qWeb 视图，继承`point_of_sale.pos_order_change_receipt`， 把优先级设置成99. 这一步我自己会手动操作
1. 通过xpath直接替换整个body节点， `<xpath expr="//div[@name='body']" position="replace">`
1. 把receipt-header删除， `<xpath expr="//div[@name='receipt-header']" position="replace"></xpath>`   这一步有可能是多余的，你来评估，因为我们替换了整个body
1. 把分隔线也删除 `<xpath expr="//hr[@style='border: none; border-top: 4px dashed black;']" position="replace"></xpath>`  这一步有可能是多余的，你来评估。因为我们替换了整个body
1. 不用考虑 changes.get('groupedData') 的情况，这个是开启course_id后才有的功能，这是西餐模式下才有的功能，我确认当前需求下不需要这考虑这个
1. 开始 <t t-foreach="changes['data']" t-as="line">  循环， 第一行放 extra_data['table_name'] ， changes.get('title')， extra_data['time'] 。  另起一行放 <t t-call="point_of_sale.pos_order_change_receipt_line" />。 最后放切割线
   第一行的table_name靠左， title居中， time靠右。 
1. 如果有 "extra_data.get('internal_note')" ， 需要打印出来。
1. 如果有 "extra_data['general_customer_note']"， 需要打印出来。
