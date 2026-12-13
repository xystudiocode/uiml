# Layout Code Syntax

### Compile
You can first write UIML code according to the other documentation, then compile it into a `Layout` in just a few lines and use it in your code:

```python
import uiml

widget_tree = uiml.UIMLLayout(compile_ui_file('my_uiml.uiml')) # Generate UI tree
layout = widget.show() # Compute UI
```

### Lookup
You can use `UIMLLayout.find_widget` to find widgets.

- Full-path mode: look up from a complete path split by `.` (e.g., `widget_tree.find_widget('root.hello_button')`)
- **Only supported in 0.3.0-alpha5 and above** Abbreviated-path mode: look up from an abbreviated path (e.g., `root.hello_button` can be abbreviated as `hello_button`)

::: tip Tip
When multiple abbreviations with the same name exist, the first one is used.
:::

- **Only supported in 0.3.0-alpha5 and above** Leading-abbreviation mode: the leading root path can be abbreviated (e.g., `root.root2.hello_button` can be abbreviated as `root2.hello_button`)

### Extensions
- *Recommended convention*: Do not compute return values directly in the `parser`; instead, store them as compilation results + syntax tree and compute them in `UIMLLayout`: compilation results make extension loading convenient; syntax tree makes lookup convenient.

Minimal return format:
```python
{
    'name': 'component name',
    'widget': 'optional, actual widget', # Only supported in 0.3.0-alpha5 and above
    'content': 'content, or widget'
}
```

#### Difference between `widget` and `content`
- `widget` has higher priority than `content` in the `show` operation; `widget` will be used as the result first.
- In `find_widget`:
- - If the path is `root.myWidget`, it returns `widget`; if there is no `widget`, it returns the `content` data.
- - If the path is `root.myWidget.subWidget`, then `subWidget` is looked up from `content`.

#### Data types of `content` and subtrees
- When `content` is a list, the next segment of data is read according to the normal logic.
- **Only supported in 0.3.0-alpha5 and above** When `content` is a `UIMLLayout`, and the query path reaches the `UIMLLayout`, the subsequent path is treated as a subtree. The subtree can have a new full path, leading-abbreviation path, or abbreviated-path mode.
- - For example: if the `content` returned by `root.MyWidget` is a `UIMLLayout`, then `root.MyWidget.branch.layout.MyButton` can be abbreviated as `root.MyWidget.MyButton`.