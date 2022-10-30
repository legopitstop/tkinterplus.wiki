Construct a form widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Form(master=root_tk)
widget.add_title("My Form")
widget.add_paragraph("Question?")
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`parent`| root, Frame or Toplevel |
|`title`| Title of the form |
|`description`| Description of the form |
|`tearoff`| Whether or not it would tear off into its own window. |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```
- .add_radio(question, *options)<br>
  Add multiple choice
- .add_checkbox(question, *options)<br>
  Add checkbox
- .add_dropdown(question, *options)<br>
  Add dropdown list
- .add_file(question, filetypes, multiple, maxsize)<br>
  Add file upload
- .add_linear_scale(question, from_, to, start, end)<br>
  Add linear scale
- .add_radio_grid(question, row, column)<br>
  Add multiple-choice grid
- .add_checkbox_grid(question, row, column)<br>
  Add checkbox grid
- .add_short_answer(question, *options)<br>
  Add short answer
- .add_paragraph(question, *options)<br>
  Add paragraph
- .add_title(question, description)<br>
  Add title and description
- .add_image(question, file, title, **kw)<br>
  Add image
- .add_submit_button(command)<br>
  Add submit button
- .add_reset_button(command)<br>
  Add reset button