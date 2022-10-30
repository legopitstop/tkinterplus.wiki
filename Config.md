Construct a config widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Config(master=root_tk, title="Config", prompt="Config")
widget.add_string(name="test", label="Test", required=True)
```
