Construct a picture widget with the parent MASTER.

Example code:
```py
img = PIL.Image.open("/path/to/image.png")
widget = tkinterplus.Picture(master=root_tk, image=img, text="Hello World")
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`image`| PIL.Image to use |
|`width`| Width of the image |
|`height`| Height of the image |
|`text`| Text to display under the image |
|`fg`| foreground color |
|`bg`| background color |
|`textvariable`| StringVar to display under the image |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```