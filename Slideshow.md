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
