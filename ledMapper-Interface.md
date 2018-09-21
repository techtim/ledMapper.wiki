# ledMapper Interface

## Input menu
Controls input image from Syphon/Spout or draw test image if "test image" toggle selected. 
Consists of:
- sliders "width" & "height" set input texture width and height
- sliders "X offset" & "Y offset" set position of the input texture
- sliders "bright", "red", "green" & "blue" filter input texture color
- toggle "test image" draws white texture, that is affected by color filter
- toggle "animate image" can be selected for more comfortable led mapping, it makes test image animate with changing color.

## Control menu
Control menu manages led controllers and how and what they sent. Controllers can be added, deleted, selected, debugged.
Consists of:
- buttons "Save"/"Load" store/recall state of all controllers, by default they stored in OSX:/Users/Shared/LedMapper, WIN:C:\Users\Public\Documents\LedMapper
- toggle "Play" enables data transmition to all hardware controllers
- toggle "Debug Controller" makes current selected controller the only who transmits data, solo mode convinient for debug
- button "Add Controller" ads new controller
- button "Delete Controller" remove selected controller
- list of controllers with ids, background color of each shows selection and status (RED: unavailable, GREEN: ok)

### Controller menu
When select row from list of controllers, GUI of selected controller appears and Grab objects change thier look.
Grab objects in selected controller are editable. In down left corner menu with Mouse Modes can be found, they change how mouse click/drag affects Grab objects.
Consists of:
- toggle "Send" enable data transmission to hardware controller 
- slider "Pix in led" set step size between leds in Grab object, for each Grab belonged to this controller
- slider "FPS" sets number of frames sended to hardware controller in second
- dropdown with color schemes: "RGB", "GRB", "BRG", etc. sets color arrangement for each pixel
- text input "IP" holds IP of hardware controller
- dropdown with LED IC types: "WS281X", "SK9822", etc. sets state of hardware controller to control needed type of LED IC
- dropdown with channels, each channel has its Grabs, each channel is hardware output to LEDS, when selected actives Grab objects belonged to this channel

## Player menu
Holds GUI and playlist to control video playback. Drag video files to ledMapper window to add video to playlist
Consists of:
- toggle "Play" enables video playback
- slider "Fade(sec)" sets fade out for playing video
- buttons "Save"/"Load" store/recall state of playlist
- buttons "Delete item" removes currently playing video
- playlist shows and selects video to play 

## Hotkeys
### Global
- key "s" save states of all menus and window
- key "l" load states of all menus and window

### In Control State
- keys "1", "2", "3", "4" switch Mouse Modes "Select Grab", "Draw Line Grab", "Draw Circle Grab", "Draw Matrix Grab" respectively
- key SHIFT for action with multiple Grabs: select, drag, etc.
- key BACKSPACE removes selected Grabs
- key combo CMD+"c" copy selected Grabs, for WIN: CTRL+"c"
- key combo CMD+"v" paste Grabs from copy buffer, for WIN: CTRL+"v"