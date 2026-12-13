# layout 代码语法

### 编译
你可以先根据其他文档，写好 UIML代码，通过几行来编译为 `Layout`，在你的代码中使用：

```python
import uiml

widget_tree = uiml.UIMLLayout(compile_ui_file('my_uiml.uiml')) # 生成 UI树
layout = widget.show() # 计算UI
```

### 查找
可以通过 `UIMLLayout.find_widget` 来查找组件。

- 完整路径模式：从完整的以 `.` 分割的路径查找（如 `widget_tree.find_widget('root.hello_button')`）
- **`仅 0.3.0-alpha5以上支持`** 简写路径模式：从一个简写的路径查找（如 `root.hello_button`可简写为 'hello_button'

::: tip 提示
出现多个同名简写时，取第一个。
:::

- **`仅 0.3.0-alpha5以上支持`** 首简写模式：开头的 根路径可以简写（如 `root.root2.hello_button` 简写为 `root2.hello_button`）

### 扩展
- *推荐规范*：返回值不要直接在`parser`计算，放成编译结果+语法树，在`UIMLLayout`计算：编译结果让扩展加载方便；语法树方便查找

返回最小格式：
```python
{
    'name': '组件名称',
    'widget': '可选，实际组件', # 仅 0.3.0-alpha5以上支持
    'content': '内容，或组件'
}
```

#### widget 和 content 的区别
- `widget` 在 `show` 操作中优先级高于 `content`，会优先使用 `widget` 作为结果。
- `find_widget`中：
- - 如果是 `root.myWidget`，会返回 `widget`，没有`widget`会返回 `content` 数据
- - 如果是 `root.myWidget.subWidget`，那么会从 `content` 中查找 `subWidget`

#### 'content' 的数据类型与子树
- 当 `content` 为列表时，会按照正常逻辑读取下一段数据
- **`仅 0.3.0-alpha5以上支持`** 当 `content` 为 `UIMLLayout`时，在查询路径查询到 `UIMLLayout`，后面路径会被认为 子树，子树可以有新的完整路径、首简写路径、简写路径模式
- - 如：当`root.MyWidget` 返回的 `content` 是 `UIMLLayout`，那么 `root.MyWidget.branch.layout.MyButton` 可以简写为 `root.MyWidget.MyButton`