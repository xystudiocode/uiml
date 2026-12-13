# 默认支持的参数
## Layout

layout是一个布局对象，里面定义了组件

- `name`：布局的名称，可以在代码中引用**必填**
- `direction`：布局的方向，可以是`v`（垂直）或`h`（水平），也可以自定义。
- `stretch`：布局的伸展属性，可以是`true`或`false`

## Widget
widget是一个组件对象，里面定义了组件的属性

tag名字需要设置成Qt的标签名，例如`QLabel`、`QPushButton`等。

- `name`：组件的名称，可以在代码中引用 **必填**
- `args`：组件的参数，可以是字符串、列表、字典等
- `kwargs`：组件的关键字参数，可以是字符串、列表、字典等
- `init_steps`: 组件的初始化步骤，可以是列表，例如`[{"name": "function", "arg": ["value"], "kwarg": {"style": "selected"}}]`
- `style`：组件的样式类名，可以是字符串，例如`big_text`等
- `signals`：组件的信号，可以是字典，例如`'clicked': self.close`
- `show_if`：通过条件判断是否渲染 **`仅 0.3.0-alpha1以上支持`**
- 其他：如果存在 `widget.set<value_name>(n)`方法，那么执行并移除该组件信息 **`仅 0.3.0-alpha1以上支持`**
- - 如：`<myWidget Text='123' />` 被解析为 `myWidget().setText('123')`，如果成功就执行该函数。

## 特殊组件
- Stretch：**此组件仅在layout生效**，`<stretch>n</stretch>`等价于`layout.addStretch(n)` **`仅 0.3.0-alpha1以上支持`**

## 扩展
- **新版本** ：**`仅 0.3.0-alpha1以上支持`** 使用 Parser API，通过 `uiml.add_parser` 注册自定义解析器，详见[自定义（新版本）](./parser.md)。
- **旧版本**：使用 `uiml.enable_namespace_api()` 和 `uiml.set_namespace(...)` 设置 `widget_parser` / `layout_parser`，详见[自定义（旧版本）](./custom.md)。