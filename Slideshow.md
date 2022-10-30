Construct a slideshow widget with the parent MASTER.

Example code:
```py
images = [
    PIL.Image.open("/path/to/image1.png"),
    PIL.Image.open("/path/to/image2.png"),
    PIL.Image.open("/path/to/image3.png")
]
widget = tkinterplus.Slideshow(master=root_tk, images=images, width=200, height=200)
widget.pack()
```
## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`images`| A list of PIL.Image to add to the slideshow |
|`buttons`| Whether or not to render the buttons |
|`button`|  |
|`activecolor`| active color |
|`disabledcolor`| disabled color |
|`width`| widget width |
|`height`| widget height |
|`state`| widget state |
|`fg`| foreground color |
|`bg`| background color |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```
- .next()<br>
  Show the next picture
- .previous()<br>
  Show the previous picture
- .start(seconds)<br>
  Flips through all the images
- .stop()<br>
  Stops flipping through all the images.