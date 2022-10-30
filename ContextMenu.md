Construct a context menu widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.ContextMenu(master=root_tk)
widget.add_command(label="Hello World")
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`showcommand`| function |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(showcommand=new_showcommand)
  ```
- .add_command()<br>
  Add a new command to the context menu
  ```py
  widget.add_command(label="Copy", type=tkinterplus.COPY)
  ```