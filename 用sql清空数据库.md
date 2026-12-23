```sql
env.cr.execute("delete from stock_move_line where id > 0;")

env.cr.execute("delete from stock_move where id > 0;")

env.cr.execute("delete from stock_picking where id > 0;")

env.cr.execute("delete from stock_quant where id > 0;")


env.cr.execute("delete from pos_order  where id>0;")
env.cr.execute("delete from pos_session  where id>0;")

env.cr.execute("delete from sale_order where id>0;")
env.cr.execute("delete from purchase_order where id>0;")


env.cr.execute("delete from account_bank_statement  where id>0;")

env.cr.execute("delete from account_payment  where id>0;")
```