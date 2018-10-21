# Connections
Here will be given detailed description how to connect basic ledMapper setup.

![RPI connection pins highlighted](https://github.com/techtim/ledMapper/blob/master/images/RPI_3_ledMapper_pinout.png)

Info about wiring and power recommended to be read [here](https://github.com/FastLED/FastLED/wiki/Wiring-leds).

Start ledMapper app. Get to Controllers tab, select "0" controller from the list under "Delete Controller" button to make Controllers GUI appear.

If RPI connected to DHCP network start Network scanner app like "Advanced IP Scanner"(WIN) or "IP Scanner"(OSX/Appstore) and find node with Raspberry Pi icon or "ledmapper" hostname.
 
In ledMapper Controllers GUI enter IP address of the found one. Then select color scheme (RGB,GRB, etc.) and select LED IC type. In lower left corner select 4 dots icon (or press keyboard button "2") then press left mouse button and drag over the screen to draw a line. Controllers GUI select Toggle "Send" to start data transmission, look at RPI ethernet port - it must be blinking.


