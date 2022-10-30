Construct a scrolledframe widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.ScrolledFrame(master=root_tk)
Label(widget, text="Content").pack()
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`container`| root, Frame or Toplevel |
|`bg_color`| background color |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```