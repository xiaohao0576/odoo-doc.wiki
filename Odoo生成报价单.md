```python
record.ensure_one()
order = record      # 取出报价单
partner = order.partner_id  # 取出报价单上的客户
item1 = order.order_line[0]


template = env['sign.template'].browse(2)   #通过id查找要使用的PDF模板


if not template:
    raise UserError("找不到PDF模板文件!")

role = template.sign_item_ids.responsible_id

sign_request = env['sign.request'].with_context(no_sign_mail=True).create({
    'template_id': template.id,
    'request_item_ids': [Command.create({'role_id': role.id, 'partner_id': env.user.partner_id.id})],
    'reference': f'报价单-{record.id}',  #这个是生成的文件名
    'state': 'sent',
})

request_item = sign_request.request_item_ids[0].sudo() # 需要用超级权限才能模拟签名


item_values = []  #填空列表

# 添加客户姓名
item_values.append(Command.create({
        'sign_item_id': 1,
        'value': partner.name
    }))

# 添加报价单号
item_values.append(Command.create({
        'sign_item_id': 5,
        'value': order.name
    }))

# 添加报价日期
item_values.append(Command.create({
        'sign_item_id': 6,
        'value': order.create_date.strftime("%Y-%m-%d")
    }))

# 添加产品描述
item_values.append(Command.create({
        'sign_item_id': 7,
        'value': item1.name
    }))

# 添加数量
item_values.append(Command.create({
        'sign_item_id': 8,
        'value': "1"
    }))

# 添加单价
item_values.append(Command.create({
        'sign_item_id': 9,
        'value': item1.price_unit
    }))

# 添加小计
item_values.append(Command.create({
        'sign_item_id': 10,
        'value': item1.price_subtotal
    }))

# 添加总价
item_values.append(Command.create({
        'sign_item_id': 11,
        'value': order.amount_total
    }))

# 添加总价
item_values.append(Command.create({
        'sign_item_id': 12,
        'value': order.amount_total
    }))    

request_item['sign_item_value_ids'] = item_values
request_item['state'] = 'completed'
sign_request['state'] = 'signed'

env["ir.config_parameter"].sudo().set_param("sign.use_custom_font", "Sun-ExtA") # 设置新字体,可生成中文

action = sign_request.get_completed_document()
```