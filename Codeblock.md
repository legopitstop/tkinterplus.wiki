Construct a codeblock widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.CodeBlock(master=root_tk)
widget.insert(0.0, "code")
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`language`| The programming language for color hilighting |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```