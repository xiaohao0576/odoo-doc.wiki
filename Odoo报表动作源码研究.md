## 报表动作模型
* 源码文件： `odoo/addons/base/models/ir_actions_report.py`
* 搜索关键字： `_name = 'ir.actions.report'`
* 点击[查看源码](https://github.com/odoo/odoo/blob/2ffd7fba6107b84f9608d3e8b27d3f70f3bcbc8d/odoo/addons/base/models/ir_actions_report.py#L137)

## 报表类型
```
    report_type = fields.Selection([
        ('qweb-html', 'HTML'),
        ('qweb-pdf', 'PDF'),
        ('qweb-text', 'Text'),
    ], required=True, default='qweb-pdf',
```

## 渲染报表函数
点击[查看源码](https://github.com/odoo/odoo/blob/2ffd7fba6107b84f9608d3e8b27d3f70f3bcbc8d/odoo/addons/base/models/ir_actions_report.py#L1117)
```
    @api.model
    def _render(self, report_ref, res_ids, data=None):
        report = self._get_report(report_ref)
        report_type = report.report_type.lower().replace('-', '_')
        render_func = getattr(self, '_render_' + report_type, None)
        if not render_func:
            return None
        return render_func(report_ref, res_ids, data=data)
```
* 如果报表类型是`qweb-pdf`,这个函数就会调用`_render_qweb_pdf`函数，点击[查看源码](https://github.com/odoo/odoo/blob/2ffd7fba6107b84f9608d3e8b27d3f70f3bcbc8d/odoo/addons/base/models/ir_actions_report.py#L1005)
* 如果报表类型是`qweb-html`,这个函数就会调用`_render_qweb_html`函数
* 如果报表类型是`qweb-text`,这个函数就会调用`_render_qweb_text`函数
