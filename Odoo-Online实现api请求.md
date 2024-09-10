Odoo的Online版本，在自动化任务中没有直接开放使用`requests`库，但有向外POST数据的的[服务器动作](https://github.com/odoo/odoo/blob/6838782baf222db4591edce5fe80f5af3a39810c/odoo/addons/base/models/ir_actions.py#L794)，也有从外部接受webhook请求的[自动化任务触发器](https://github.com/odoo/odoo/blob/6838782baf222db4591edce5fe80f5af3a39810c/addons/base_automation/controllers/main.py#L6)。结合这两个功能，可以模拟出向外做http请求，步骤如下。

# 一、创建Transient Model
![image](https://github.com/user-attachments/assets/246d3523-5c24-4f69-9e66-9a3c9238be50)

# 二、设置Access Rights
![image](https://github.com/user-attachments/assets/210342b2-626f-4854-a69f-927665878baa)

# 三、设置自动化发送任务
![image](https://github.com/user-attachments/assets/cfd60b6c-9305-4243-9519-d78a65a9e2b3)

# 四、设置接受回复webhook
![image](https://github.com/user-attachments/assets/df835989-8d67-40cf-9a04-d9c41f2d062a)

# 五、设置webhook中转服务器
可以使用AWS Api gateway + Lambda 来实现数据中转和对接， 也可以使用[webhook](https://github.com/adnanh/webhook)这个Golang编写的工具，自己在服务器上配置。
或者自己编写一个程序

