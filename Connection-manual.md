# Setup guide
Here will be given detailed description how to connect basic ledMapper setup.
[Info](https://github.com/FastLED/FastLED/wiki/Wiring-leds) about wiring and power recommended to be read.

### Raspberry Pi Wiring
![RPI connection pins highlighted](https://github.com/techtim/ledMapper/blob/master/images/RPI_3_ledMapper_pinout.png)

Connect your __WS281x__ strip to RPI:
- Data pin to one of the green pins (each is a channel selected in the app)
- Ground pin to any black marked pin

For __Data+Clock__ strips like SK9822(currently supported), APA102, LPD8806 connect:
- Data pin to light blue pin marked DATA(2)
- Clock pin to light blue pin marked CLOCK(2)
- Ground pin to any black marked pin

Double check wiring and power up Raspberry and strip.

### Application setup

Start ledMapper app. Get to Controllers tab, select "0" controller from the list under "Delete Controller" button to make Controllers GUI appear.
<p align="center">
<img alt="Controllers GUI" src="https://github.com/techtim/ledMapper_wiki/blob/master/controllers_gui.png"></p>

If using static network or direct connection from computer to Raspberry, it's default static IP is "192.168.2.102"
which set as default in controllers GUI if not fix it manually in IP field. Check your Network settings, your IP must be in the same subnetwork "192.168.2.X" and mask "255.255.255.0"
<p align="center">
<img alt="Controllers GUI" src="https://github.com/techtim/ledMapper_wiki/blob/master/static-network-conf.png"></p>

If RPI connected to DHCP network start Network scanner app like "Advanced IP Scanner"(WIN) or "IP Scanner"(OSX/Appstore) and find node with Raspberry Pi icon or "ledmapper" hostname.
<p align="center">
<img alt="win ip scanner" src="https://github.com/techtim/ledMapper_wiki/blob/master/advanced-ip-scanner.png">
<img alt="osx ip scanner" src="https://github.com/techtim/ledMapper_wiki/blob/master/ip-scanner-appstore.png"></p>

In ledMapper Controllers GUI enter IP address of the found one. Then select color scheme (RGB,GRB, etc.) and select LED IC type. 
<p align="center">
<img alt="Controllers GUI" src="https://github.com/techtim/ledMapper_wiki/blob/master/mouse_state_change.png"></p>

In lower left corner select 4 dots icon (or press keyboard button "2") then press left mouse button and drag over the screen to draw a line. 

In Controllers GUI select Toggle "Send" to start data transmission, look at RPI ethernet port - it must be blinking.

Drag and drop video file(s) to the app, then go to the "Player" tab and select video to play in the list


