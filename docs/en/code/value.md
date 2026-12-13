# Default support parameters
## Layout
layout is a layout object that defines the components inside

- `name`: The name of the layout, which can be referenced in the code **must-fill**
- `direction`: The direction of the layout, which can be `v` (vertical) or `h` (horizontal), or it can be customized
- `stretch`: The stretch property of the layout, which can be `true` or `false`

## Widget
widget is a component object that defines the properties of the component

The tag name needs to be set to a Qt widget name, such as `QLabel`, `QPushButton`, etc.

- `name`: The name of the component, which can be referenced in the code **must-fill**
- `args`: The arguments of the component, which can be a string, list, dictionary, etc.
- `kwargs`: The keyword arguments of the component, which can be a string, list, dictionary, etc.
- `init_steps`: The initialization steps of the component, which can be a list, for example `[{"name": "function", "arg": ["value"], "kwarg": {"style": "selected"}}]`
- `style`: The style class name of the component, which can be a string, for example `big_text`
- `signals`: The signals of the component, which can be a dictionary, for example `'clicked': self.close`
- `show_if`: Determines whether to render based on a condition **Only supported in 0.3.0-alpha1 and above**
- Others: If there is a `widget.set<value_name>(n)` method, then execute it and remove the component info **Only supported in 0.3.0-alpha1 and above**
- - For example: `<myWidget Text='123' />` is parsed as `myWidget().setText('123')`, and if it succeeds, the function is executed.

## Sepcial widget
- Stretch：**This component only works in the `layout`.**，`<stretch>n</stretch>`等价于`layout.addStretch(n)` **Only supported in 0.3.0-alpha1 and above**

## Extend
- **New version (recommended)**: Use the Parser API and register custom parsers with `uiml.add_parser`; see [Customization (New Version)](./parser.md).
- **Old version**: Use `uiml.enable_namespace_api()` and `uiml.set_namespace(...)` to set `widget_parser` / `layout_parser`; see [Customization (Old Version)](./custom.md).