
```
html_body = '''<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>多语言黑白表格 (576px 宽度)</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@100..900&display=swap" rel="stylesheet">

    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Khmer:wght@100..900&display=swap" rel="stylesheet">

    <style>
        /* CSS 样式 */
        body {
            /* Prioritize Noto Sans Khmer first for broad support, then Noto Sans SC, then a generic sans-serif */
            font-family: 'Noto Sans Khmer', 'Noto Sans SC', sans-serif;
            background-color: #FFFFFF;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
            margin: 0;
            padding: 0px;
            box-sizing: border-box;
        }

        .page-container {
            max-width: 576px;
            width: 100%;
            background-color: #FFFFFF;
            padding: 5px;
            box-sizing: border-box;
        }

        table {
            border-collapse: collapse;
            width: 100%;
            background-color: #FFFFFF;
            color: #000000;
            font-size: 24px;
        }

        th, td {
            border: 1px solid #000000;
            padding: 1px 3px;
            text-align: left;
        }

        th {
            background-color: #000000;
            font-weight: bold;
            color: #FFFFFF;
        }

        .col-qty {
            width: 30px;
            text-align: center;
        }

        .col-product {
            width: auto;
            /* No specific font rule here, it inherits from body */
        }
    </style>
</head>
<body>
    
    <div><h2 style="text-align: center; font-size: 28px;">已下单菜品(Table <TABLE_NUMBER/>)</h2></div>
    <div class="page-container">
        <table>
            <thead>
                <tr>
                    <th class="col-qty">QTY</th>
                    <th class="col-product">Product</th>
                </tr>
            </thead>
            <tbody>
<TABLE_BODY/>
            </tbody>
        </table>
    </div>
    <div style="padding-left: 15px; font-size: 24px;"><p><ORDER_TIME/></p></div>

</body>
</html>'''


order_number = env.context.get("order_number","")
order = env['pos.order'].search(domain=[("session_id.config_id", "=", 2),("tracking_number", "=", order_number)], order='id desc', limit=1)

if order:
    tbody = ''
    for line in order.lines:
        tbody += f'''<tr>
                        <td class="col-qty">{int(line.qty)}</td>
                        <td class="col-product">{line.full_product_name}</td>
                </tr>'''
    
    html_body = html_body.replace('<TABLE_BODY/>', tbody)
    
    now = datetime.datetime.now() + datetime.timedelta(hours=7)
    formatted_time = now.strftime("%Y-%m-%d %H:%M:%S")
    html_body = html_body.replace('<ORDER_TIME/>', formatted_time)
    html_body = html_body.replace('<TABLE_NUMBER/>', str(order.table_id.table_number))
   
    
    toimage = env['ir.actions.report']._run_wkhtmltoimage
    
    images = toimage(bodies=[html_body], width=576, height=0, image_format='png')
    
    img = b64encode(images[0]).decode("utf-8")
    
    order.write({'x_studio_orderlines': img})
    
    action = {'img': img}
```