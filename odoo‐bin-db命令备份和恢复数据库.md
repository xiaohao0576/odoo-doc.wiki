## 备份数据库(包含文件)
```
./odoo-bin db --config /path/to/odoo.conf dump dbname /tmp/dbname.zip
```

## 备份数据库(不包含文件)
```
./odoo-bin db --config /path/to/odoo.conf dump --no-filestore dbname /tmp/dbname.zip
```

## 恢复数据库
```
./odoo-bin db --config /path/to/odoo.conf load --force dbname /tmp/dbname.zip
```

## 复制数据库
```
odoo-bin db --config /path/to/odoo.conf duplicate --force old_db new_db
```

## 重命名数据库
```
./odoo-bin db --config /path/to/odoo.conf rename old_db new_db
```

## 删除数据库
```
./odoo-bin db --config /path/to/odoo.conf drop mydb
```
