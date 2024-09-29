先从前端的一个JS方法开始

https://github.com/odoo/odoo/blob/b0d51f52e6820455343bc7fbce70866bddea8a5b/addons/point_of_sale/static/src/app/store/pos_store.js#L258

```javascript
    async load_server_data() {
        const loadedData = await this.orm.silent.call("pos.session", "load_pos_data", [
            [odoo.pos_session_id],
        ]);
        await this._processData(loadedData);
        return this.after_load_server_data();
    }
```
上面的方法，用orm方法调用了后端`pos.session`中的`load_pos_data`方法
https://github.com/odoo/odoo/blob/b0d51f52e6820455343bc7fbce70866bddea8a5b/addons/point_of_sale/models/pos_session.py#L1620
```python
    def load_pos_data(self):
        loaded_data = {}
        self = self.with_context(loaded_data=loaded_data)
        for model in self._pos_ui_models_to_load():
            loaded_data[model] = self._load_model(model)
        self._pos_data_process(loaded_data)
        return loaded_data
```

`_pos_ui_models_to_load()`方法里面列出了需要导出数据的model名称列表
```python
    @api.model
    def _pos_ui_models_to_load(self):
        models_to_load = [
            'res.company',
            'decimal.precision',
            'uom.uom',
            'res.country.state',
            'res.country',
            'res.lang',
            'account.tax',
            'pos.session',
            'pos.config',
            'pos.printer',
            'pos.bill',
            'res.partner',
            'stock.picking.type',
            'res.users',
            'product.product',
            'product.pricelist',
            'res.currency',
            'pos.category',
            'pos.combo',
            'pos.combo.line',
            'product.packaging',
            'account.cash.rounding',
            'pos.payment.method',
            'account.fiscal.position',
        ]

        return models_to_load
```

`_load_model`方法使用了Python的`getattr`内置方法，用反射的方式通过拼接字符串去调用对象的方法
```python
    def _load_model(self, model):
        model_name = model.replace('.', '_')
        loader = getattr(self, '_get_pos_ui_%s' % model_name, None)
        params = getattr(self, '_loader_params_%s' % model_name, None)
        if loader and params:
            return loader(params())
        else:
            raise NotImplementedError(_("The function to load %s has not been implemented.", model))
```
以`pos.printer`模型举例
```
loader = getattr(self, '_get_pos_ui_pos_printer',None)
params = getattr(self, '_loader_params_pos_printer, None)

return loader(params())
相当于先调用`_loader_params_pos_printer`这个方法，获取doman和字段列表
然后再把得到了params传到`_get_pos_ui_pos_printer`方法中，去数据库调取数据
```
最后，不能用 loader和params方式直接获取的数据，调用_pos_data_process方法去计算
https://github.com/odoo/odoo/blob/b0d51f52e6820455343bc7fbce70866bddea8a5b/addons/point_of_sale/models/pos_session.py#L1660