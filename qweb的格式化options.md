### 浮点数格式化
保留两位小数

`<span t-out="doc.amount_total" t-options="{'widget': 'float', 'precision': 2}"/>`

### 日期格式化
`<t t-out="doc.date_order" t-options='{"widget": "date", "format": "YYYY-MM-dd"}'/>`