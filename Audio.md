Construct an audio widget with the parent MASTER.

Example code:
```py
widget = tkinterplus.Audio(master=root_tk)
widget.load("/path/to/sound.mp3")
widget.pack()
```

## Arguments
| Argument | Value |
|--|--|
|`master`| root, Frame or Toplevel |
|`controls`| Whether or not it should display the controls |
|`state`| State of the widget |

## Methods
- .configure()<br>
  All attributes can be configured and updated.
  ```py
  widget.configure(bg_color=new_color)
  ```
- .load(file)<br>
  Load a sound file to play
- .volume_up(file)<br>
  Turns the volume up
- .volume_down(file)<br>
  Turns the volume down
- .volume_mute(file)<br>
  Mutes the audio
- .play(loops, start, fade_ms)<br>
  Play the audio
- .stop()<br>
  Stop the audio
- .pause()<br>
  Pause the audio
- .unpause()<br>
  Play the audio at the current time
- .seek(pos)<br>
  Change the time of the audio
- .toggle()<br>
  Toggle play, pause and unpause states of the widget.