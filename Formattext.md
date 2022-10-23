Example code:
```py
var = tkinterplus.FormatVar()
var.insert(0.0, "Bold")
var.add_style(0.0, END, StyleType.BOLD)

widget = tkinterplus.FormatText(master=root_tk, variable=var)
widget.pack()
```
