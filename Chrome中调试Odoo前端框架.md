# 获取app和常用对象
```
const appArray = Array.from(owl.App.apps);

const app = appArray[0];

const orm = app.env.services.orm;

const rpc = app.env.services.rpc;

const http = app.env.services.http;

const action = app.env.services.action;
```

# action服务中的有用的方法
loadAction, doAction
