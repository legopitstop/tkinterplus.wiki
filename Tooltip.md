Construct a tooltip widget with the parent MASTER.

Example code:
```py
lbl = Label(text="Hover me!")
lbl.pack()

tkinterplus.Tooltip(master=lbl, text="Tooltip")
```
## Arguments
| Argument | Value |
|--|--|
|`parent`| root, Frame or Toplevel |
|`text`| string |
|`textvariable`| StringVar |
|`bg`| background color |
|`fg`| foreground color |
|`ipadx`| integer |
|`ipady`| integer |
|`state`| disabled, normal, active |
|`anchor`| n, e, s, w, ne, nw, se, sw, center |
|`x`| integer |
|`y`| integer |
|`borderwidth`| integer |
|`bordercolor`| border color |
|`width`| integer|
|`height`| integer |
|`delay`| ms |
|`follow`| boolean |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```
- .moveto(x, y)<br>
  Location on the screen to move the tooltip to
- .show(x, y)<br>
  Show the tooltip at the position
- .hide()<br>
  Hide the tooltip