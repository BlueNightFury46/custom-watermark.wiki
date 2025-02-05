# Custom-watermark
> This mod adds a customisable watermark to your client that you can modify and edit using the built-in GUI
<br><br>

## Keybinds
### `watermark.gui` - `Opens the custom-watermark gui (set to the V key by default)`
<br>

## Colour options
Here are the colour options currently implemented in the mod, more will be implemented soon...
<br>
> 
### `white`
### `blue`
### `red`
### `blue`
### `green`
### `yellow`
<br><br>

## Custom tags
Custom-watermark has some tags that use in game data to allow for a more customisable gui, here they are:<br><br>

`{fps}` - shows the current frames-per-second (fps)
<br>
`{health}` - shows your current player health (including decimal places)
<br>
`{time}` - shows the current time (systemclock) 
<br>
`{date}` - shows the current date 
<br>
`{username}` - displays your username
<br>

*To show the data, put the tags (with the brackets) in any part of your watermark text. Here is an example:*

```fps={fps}, health={health}```

This will show up as:

```fps=144, health=18.2```
*The 144 fps and 18.2 health are just example numbers*


## Json config
Custom-watermark includes a JSON config file, which can be found in the .minecraft/config folder. This config file is used to store preference data, but can also be used to directly modify the watermark configuration, as an alternative to the GUI

<br>
custom-watermark.json

```json
{
"x":10,
"y":10,
"txt":"FPS: {fps}",
"colour":"literal{white}"
}
```
<br>

### How to temporarily disable the watermark
To temporarily disable the watermark, remove all of the text from the watermark text bar and press the "apply changes" button




