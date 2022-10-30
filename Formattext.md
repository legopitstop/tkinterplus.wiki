Construct a formattext widget with the parent MASTER.

Example code:
```py
var = tkinterplus.FormatVar()
var.insert(0.0, "Bold")
var.add_style(0.0, END, StyleType.BOLD)

widget = tkinterplus.FormatText(master=root_tk, variable=var)
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`format`| The format type to export |
|`variable`| FormatVar for this widget |
|`controls`| Whether or not to render the formatting controls |
|`fg`| foreground color |
|`bg`| background color |
|`width`| widget width |
|`height`| widget height |
|`insertbackground`| insert background color |
|`selectbackground`| selected background color |
|`selectforeground`| selected foreground color |
|`button_bg`| button background color |
|`button_fg`| button foreground color |
|`button_activebackground`| button active background color |
|`button_activeforeground`| button active foreground color |
|`button_disabledforeground`| button disabled foreground color |
|`border_width`| border thickness |
|`border_color`| border color |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```