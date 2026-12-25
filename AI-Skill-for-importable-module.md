---
name: odoo-importable-module
description: >-
  为 Odoo 20 编写可导入模块（data/importable module）时使用；帮助 AI 在不编写
  Python 模块代码的前提下，正确使用 XML 数据、动态模型、字段、服务器动作、
  自动化规则、网站动作端点和显式声明的前端资源。
---

# Odoo 可导入模块编写指南

## 目标与硬性边界

可导入模块是通过 `base_import_module` 上传 ZIP 安装的数据模块，面向不能部署自定义 Python 代码的 Odoo 环境。它不是普通 addon 的精简版：**用 XML/CSV 等数据描述配置与行为，不要把 Python 模块代码塞进 ZIP。**

- 不创建业务逻辑用的 `.py` 文件，不使用 Python `controllers/`、模型继承、`__init__.py` 导入、任意 Python 方法或外部 Python 包。导入器不会按普通 addon 的方式加载这些代码；清单中列出的不支持的数据文件扩展名也会被跳过。
- `__manifest__.py` 是必要的模块清单，不是放业务逻辑的地方。`__init__.py` 可留空（便于将来改为普通 addon），但不能依赖其中的代码执行。
- 清单中的数据文件和资产路径必须逐个列出。**不要用 `*`、`**` 或其他 glob 通配符**。导入模块不展开通配符，资产路径含通配符会被导入器拒绝；数据清单未列出的文件不会被导入。
- 先检查目标 Odoo 版本、实例已安装的应用和本仓库实现，再选择数据记录和 XML ID。不要臆造字段、触发器、模型 XML ID 或可用 sandbox API。

Odoo 20 官方教程：<https://www.odoo.com/documentation/20.0/developer/tutorials/importable_modules.html>

## 模块结构与清单

可采用如下结构；目录名应与清单中的模块名一致：

```text
my_module/
├── __manifest__.py
├── __init__.py                 # 可选、保持为空
├── models/
│   └── models.xml
├── security/
│   ├── ir.model.access.csv
│   └── rules.xml
├── views/
│   └── views.xml
├── actions/
│   └── actions.xml
└── static/
    └── src/js/example.js
```

示例清单（按实际文件逐项增删）：

```python
{
    "name": "My Customization",
    "version": "1.0",
    "depends": ["base"],
    "data": [
        "models/models.xml",
        "security/ir.model.access.csv",
        "security/rules.xml",
        "views/views.xml",
        "actions/actions.xml",
    ],
    "assets": {
        "web.assets_backend": [
            "my_module/static/src/js/example.js",
        ],
    },
}
```

- `depends` 写模块的真实依赖。引用 `sale.order`、邮件、网站、自动化等能力时，声明提供该能力的模块依赖；不要假定所有数据库都已安装它们。导入模块的实例必须安装 `base_import_module`，但通常不必把它写成业务模块依赖。
- 按依赖顺序排列 `data`：先模型，再字段/选择项，再访问控制、视图、动作与菜单，以及引用它们的规则。XML 数据会按清单顺序处理，前向引用通常会失败。
- 每个 XML、CSV、SQL 数据文件都要明确写入 `data`（演示数据按需用 `demo`）。Odoo 20 的导入实现处理 `data`/`init_xml` 中的 XML、CSV、SQL；其他扩展名可能被跳过，不要把“ZIP 中存在”当作“会被导入”。
- `static/` 下的文件会随包导入，但需要进入前端 bundle 的每个文件都要在 `assets` 中单独声明。资产声明不可使用通配符。
- ZIP 顶层应是模块目录，目录内直接包含 `__manifest__.py`。导入器也支持按依赖顺序导入多个模块目录，但不要为了绕过依赖问题而拆包。

## 在 XML 中创建模型和字段

数据模块可创建真正的 Odoo 模型和字段，不只是修改已有界面：

1. 用 `ir.model` 创建模型，技术名必须以 `x_` 开头，例如 `x_estate.property`。
2. 用 `ir.model.fields` 创建字段；**自定义字段技术名也必须以 `x_` 开头**，如 `x_name`、`x_total_area`。
3. 视字段类型配置 `ttype`、`field_description`、`required`、`readonly`、`relation`、`ondelete`、`domain` 等属性。`selection` 字段还要创建对应的 `ir.model.fields.selection` 项。
4. 用 `ir.default` 设静态默认值；它不能代替 Python 中依赖当前时间或其他运行时上下文的动态默认值。
5. 关系字段同样可定义：Many2one 指定 `relation`；Many2many 可在确有需要时指定关系表和列；One2many 指定 comodel 及其 Many2one `relation_field`。
6. 用访问控制 CSV 和记录规则保护新模型。视图中隐藏字段不构成访问控制；按最小权限配置 CRUD、分组和记录范围。

示例：

```xml
<odoo>
    <record id="model_estate_property" model="ir.model">
        <field name="name">Estate Property</field>
        <field name="model">x_estate.property</field>
    </record>

    <record id="field_estate_property_name" model="ir.model.fields">
        <field name="model_id" ref="my_module.model_estate_property"/>
        <field name="name">x_name</field>
        <field name="field_description">Name</field>
        <field name="ttype">char</field>
        <field name="required">True</field>
    </record>
</odoo>
```

创建字段之前先创建其模型；创建字段之后再把它放入视图、动作或规则。XML ID 需要在本模块内唯一，并与引用保持一致。

## 计算字段与 related 字段

- 可在 `ir.model.fields` 中声明 `compute` 和 `depends`。计算字段默认存储；按需显式设置 `store` 和 `readonly`。
- 计算代码也是受限 sandbox 中运行的 Python，不是普通 Python 方法。计算记录集叫 `self`，而不是服务器动作的 `records`。
- sandbox 禁止属性赋值（例如 `record.x_total = value`）；用字典赋值：`record['x_total'] = value`。字段值仍可用属性读取。
- 计算字段不能定义 Python 模块里的 `inverse` 或 `search` 方法。若需求依赖这些能力，明确告知用户这是 data module 的限制，并提出可行替代方案，而不是伪造配置。
- related 字段通过 `related` 路径读取关联字段；确认每一段关系和目标字段确实存在，并审查跨模型访问的数据权限。

```xml
<record id="field_estate_property_total_area" model="ir.model.fields">
    <field name="model_id" ref="my_module.model_estate_property"/>
    <field name="name">x_total_area</field>
    <field name="field_description">Total Area</field>
    <field name="ttype">float</field>
    <field name="depends">x_living_area,x_garden_area</field>
    <field name="compute"><![CDATA[
for property in self:
    property['x_total_area'] = property.x_living_area + property.x_garden_area
    ]]></field>
</record>
```

## 服务器动作：在受限环境运行 Python 逻辑

不能添加 Python 模块代码，不等于不能实现任何 Python 逻辑。可用 `ir.actions.server` 的 `state="code"`：它在 `safe_eval` 环境中执行，适合按钮动作、批量处理和简单业务规则。

常见上下文包括 `env`、`model`、`record`、`records`、`user`、`uid`、`UserError`、`log`、`_logger`、日期/时间工具、`float_compare`、base64 工具和 `Command`。确切变量取决于动作类型与 Odoo 版本；只使用对应官方文档和目标版本源码确认可用的对象。

- 单记录场景通常看 `record`；动作可能从列表批量运行，循环处理 `records`，不要假设始终只有一条记录。
- 若要让客户端执行返回动作，将结果赋给变量 `action`。
- `safe_eval` 不是完整 Python：不可 `import`、访问操作系统/文件、使用 `print`，也不能进行计算字段那种属性赋值。不要尝试绕过 sandbox。
- 代码应遵守当前用户的 ACL、记录规则和公司上下文。不要为了“让它跑通”就随意 `.sudo()`；对批量操作、重复执行、缺失关联记录和无权限情况作明确处理。
- 将代码内容放在 XML `CDATA` 中，防止 XML 将代码字符误解析。

```xml
<record id="action_estate_refuse_offers" model="ir.actions.server">
    <field name="name">Refuse all offers</field>
    <field name="model_id" ref="my_module.model_estate_property"/>
    <field name="state">code</field>
    <field name="code"><![CDATA[
for property in records:
    property.x_offer_ids.write({'x_status': 'refused'})
    ]]></field>
</record>
```

动作可通过视图按钮调用，或设置 `binding_model_id` 与 `binding_view_types` 将其加入列表/表单的动作菜单。XML ID 必须引用实际存在的服务器动作。

## 自动化规则：优先覆盖生命周期事件

需要在记录创建、字段变更、状态流转、日期到期等场景自动执行逻辑时，优先评估 `base.automation`，不要只拦截某个界面按钮。自动化能覆盖通过其他入口触发的业务流程，是扩展标准模型的常用方式。

- 自动化功能来自 `base_automation`，必须声明为依赖。
- 先创建关联的 `ir.actions.server`，再创建 `base.automation` 并关联动作；动作模型与规则模型必须一致。
- 根据真实需求选择触发器（例如创建、创建/更新、状态变更、定时），配置对应的触发字段和筛选 domain。字段触发过宽会造成多余执行甚至递归更新。
- 对写回同一模型的动作设计幂等条件，并检查触发字段，防止动作反复触发。需要确保“变更前/变更后”的条件时，分别使用合适的前置/应用条件。
- 不要凭记忆写 selection 值或字段 XML ID。先从目标版本源码、标准模块 XML 或实例元数据确认。

## Website 动作端点（需要 `website`）

安装并依赖 `website` 后，可把代码服务器动作发布为网站动作。它不是 Python controller，也不能定义 `@http.route`：

```xml
<record id="server_action_property_api" model="ir.actions.server">
    <field name="name">Published Properties API</field>
    <field name="model_id" ref="my_module.model_estate_property"/>
    <field name="state">code</field>
    <field name="website_published">True</field>
    <field name="website_path">properties</field>
    <field name="code"><![CDATA[
properties = request.env['x_estate.property'].search([
    ('x_api_published', '=', True),
])
response = request.make_json_response([
    {'name': property.x_name}
    for property in properties
])
    ]]></field>
</record>
```

端点路径为 `/website/action/<website_path>`；动作上下文会提供 `request`。可用 `request.get_http_params()` / `request.get_json_data()` 读取请求，`request.make_response()` 或 `request.make_json_response()` 构造响应，`request.render()` 渲染 QWeb，`request.redirect()` 重定向，`request.not_found()` 返回 404。通过 `response` 变量返回响应；不要同时依赖 `action` 和 `response`。

**发布网站动作就是公开攻击面，必须主动设计安全边界：**

- 只查询明确允许公开的数据，限制输出字段和返回数量；不要将任意请求参数直接用作模型名、domain、字段名或写入值。
- 以公开用户实际身份验证 ACL 和记录规则。官方教程特别提醒：动作 `model_id` 所指模型若不满足公开用户运行动作所需的访问权限，端点会返回 403；不要通过无差别公开写权限或无条件 `sudo()` 来掩盖问题。用目标版本和实际公开用户测试权限配置。
- 需要公开只读 API 时，确保公开用户不能写入/删除，并用记录规则限制可读范围。公开端点绝不能信任客户端传入的记录 ID 或字段。
- HTML 响应用 QWeb 的转义渲染；不要用 f-string 拼接未转义的用户/数据库内容。JSON 响应优先使用 `make_json_response()`。
- 验证未登录、无权限、未发布记录、恶意/畸形参数及空结果等情况。

## 前端资产与其他数据

导入模块可包含 JavaScript、CSS 等 `static/` 资源，例如添加 web client 组件、视图扩展或 tour。它们和普通 Python addon 一样遵循 Odoo 前端模块/bundle 机制，但必须将每个资源文件显式写入 `assets`；不支持 `static/src/**/*.js` 这种 glob。

导入器也支持清单声明的 XML、CSV、SQL 数据文件，以及 `i18n/` 下的 `.po` 翻译文件。对 SQL 应保持克制：它绕过 ORM 的访问控制、字段转换和缓存机制；优先使用 XML/CSV 和 ORM 数据机制，只有确实需要且理解副作用时才使用。

## 更新、重导入与限制

- 导入或部署模块需要管理员权限；仅首次导入时依赖模块会按需安装，且实例必须有对应应用。
- 重导入更新 XML 数据；`noupdate="1"` 数据需通过 Force init 才会更新。删除 XML 记录或字段不会自动清理由旧版本创建的数据。
- 已创建字段类型通常不能直接改型。重导入前评估字段/模型迁移；复杂变更优先在测试数据库验证，必要时使用全新数据库或先卸载模块。
- 演示数据需通过导入选项和 `demo` 声明按需启用，不要把必须的生产配置放在演示数据里。

## 生成完成前的自检清单

- [ ] 目标是可导入模块而不是普通 addon；没有 Python 业务文件、Python controller 或模型继承。
- [ ] 模型和自定义字段技术名均以 `x_` 开头；所有字段/模型/XML ID 引用存在且一致。
- [ ] `depends` 包含每项使用能力的提供模块；导入 XML 顺序满足模型、字段、访问控制、视图、动作和规则的依赖。
- [ ] `data` 和 `assets` 的文件逐个列出，无 `*`/`**`；需要处理的数据文件扩展名受导入器支持。
- [ ] 新模型有最小必要访问权限与记录规则；网站端点以公开用户实际验证，不扩大公开写权限。
- [ ] 计算字段用了正确的 sandbox 变量、`depends` 和字典赋值；服务器动作兼顾批量记录、权限和重复运行。
- [ ] 自动化规则只在必要触发器/字段/条件下运行，并避免递归。
- [ ] Website 端点只返回允许公开的数据，正确构造响应，且不拼接未转义 HTML。
- [ ] 在目标 Odoo 20 测试数据库导入 ZIP，验证依赖安装、模型/视图、权限、按钮、自动化、网站端点和重导入行为。

## 本仓库实现核对点

当文档和目标环境行为有出入时，以部署版本为准，并检查以下实现：

- `addons/base_import_module/models/ir_module.py`：ZIP 中哪些清单/数据/静态文件会被提取与导入、资产 glob 拒绝、依赖顺序。
- `addons/base_import_module/tests/test_import_module.py`：数据文件必须列入清单、未支持扩展名被忽略、SQL/XML/CSV 和通配符资产的导入测试。
- `odoo/addons/base/models/ir_actions.py`：服务器动作执行及 `safe_eval` 上下文。
- `addons/base_automation/models/base_automation.py`：自动化触发器、触发字段和 domain。
- `addons/website/models/ir_actions_server.py`：网站动作的 `request` / `response` 行为。
