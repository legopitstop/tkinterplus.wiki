Construct an Accordion widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Accordion(master=root_tk, text="Accordion")
Label(widget, text="Content").pack()
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`text`| string |
|`textvariable`| StringVar |
|`bg_color`| background color |
|`bg_header_color`| background header color |
|`disabled_bg_header_color`| disabled background header color |
|`active_bg_header_color`| active background header color |
|`active_fg_header_color`| active foreground header color |
|`fg_header_color`| foreground header color |
|`show_icon`| [Icon](./icon) |
|`hide_icon`| [Icon](./icon) |
|`name`| string |
|`variable`| StringVar |
|`state`| normal, active, disabled |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(text=new_text)
  ```
- .show()<br>
  Shows the contents of the widget
- .hide()<br>
  Hides the contents of the widget