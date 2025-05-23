在Odoo的Window Action中，可以定义domain和context，domain可以过滤显示的数据，context可以设置字段的默认值，以下是常用的一些关于日期和时间的设置


```python
# 把check in的默认值设置为当天的5点钟，UTC时间
'default_x_studio_check_in_time':datetime.datetime.now().strftime("%Y-%m-%d 05:00:00")

把check out的默认值设置为第二天的5点，UTC时间
'default_x_studio_check_out_time':(datetime.datetime.now() + datetime.timedelta(days = 1)).strftime("%Y-%m-%d 05:00:00")

把输日期默认设置为当天, 时区是+7区
'default_x_processing_date':(datetime.datetime.utcnow() + datetime.timedelta(hours = 7)).strftime("%Y-%m-%d")
```