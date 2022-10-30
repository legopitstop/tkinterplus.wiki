Construct a footer widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Footer(master=root_tk, text="Accordion")
widget.add_button(text="OK")
widget.add_button(text="Cancel", commnad=root_tk.destroy)
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`bg_color`| background color |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```
- .config_button(index, ...)<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(text=new_text)
  ```
- .add_button(text, command, padx, pady, ipadx, ipady)<br>
  Add a button to the footer
- .remove_button(index)<br>
  Remove a button from the footer