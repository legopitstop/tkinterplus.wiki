Construct a paragraph widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Paragraph(master=root_tk)
widget.insert(0.0, "text")
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`variable`| FormatVar to read |
|`type`| format type |
|`bg_color`| background color |
|`fg_color`| foreground color |
|`border_width`| border thickness |
|`border_color`| border color |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```
- .load_document(fp)<br>
  Load the contents of a document
- .load_format(file)<br>
  Load a JSON that contains the format for the chars
- .insert(index1, index2, chars)<br>
  Insert text in the widget
- .delete(index1, index2)<br>
  Remove the text in the widget
