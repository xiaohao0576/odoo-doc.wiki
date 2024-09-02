Odoo的Sign应用，默认中文字体乱码。需要在系统参数里面添加一对键值

进入 Settings -> Technical -> System Parameters，点击New，添加以下键值

```
key: sign.use_custom_font
value: Sun-ExtA
```
Sun-ExtA字体包含了简体中文、繁体中文、日文、韩文，虽然也有柬埔寨语，但是打印出来组合方式不对。

如果文档需要添加柬埔寨语，可以使用以下值
```
key: sign.use_custom_font
value: KhmerOS
```

https://github.com/GravityPDF/mpdf-core-fonts/blob/master/Sun-ExtA.ttf

https://github.com/GravityPDF/mpdf-core-fonts/blob/master/KhmerOS.ttf

相关代码
```python
    def _get_font(self):
        custom_font = self.env["ir.config_parameter"].sudo().get_param("sign.use_custom_font")
        # The font must be a TTF font. The tool 'otf2ttf' may be useful for conversion.
        if custom_font:
            pdfmetrics.registerFont(TTFont(custom_font, custom_font + ".ttf"))
            return custom_font
        return "Helvetica"
```