即使是社区版本，Odoo也可以支持条码扫描的，点击[点击查看源码](https://github.com/odoo/odoo/blob/49061347c181b1a451435bc363bb9508db8b6fab/addons/barcodes/models/barcode_events_mixin.py#L24)

主要的实现方式是，Model继承`barcodes.barcode_events_mixin`，重写`def on_barcode_scanned(self, barcode)`函数。

在表单的字段里面添加`<field name="_barcode_scanned" widget="barcode_handler"/>`，Odoo检测到扫码动作后，就会触发on_barcode_scanned定义的动作。

详细教程： https://youtu.be/o2THTpLmUec?si=UYgwiUBAkgqmgU9L