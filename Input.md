Construct an input widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Input(master=root_tk, type=Input.FILE)
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`type`| The type of input |

## Types
|Name|
|--|
|`color`|
|`text`|
|`password`|
|`number`|
|`file`|
|`directory`|

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```