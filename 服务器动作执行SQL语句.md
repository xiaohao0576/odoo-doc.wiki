在计划动作中，输入SQL代码，然后手动执行即可

```
try: 
    query = "UPDATE pos_order SET table_id = 28 WHERE id = 153;"
    env.cr.execute(query)
except Exception as e:
    log(str(e))
```