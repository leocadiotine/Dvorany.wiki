*__Disclaimer__: to create a Dvorany, you'll need to flash a custom firmware to your Arduino. But don't worry, you can always fall back to the factory firmware if you want to use your arduino on a different project. Instructions on how to do this can be found [here](https://github.com/leocadiotine/Dvorany/wiki/Resetting-your-Uno-R3%27s-default-firmware).*

The instructions below are for the [Arduino Uno R3](http://arduino.cc/en/Main/arduinoBoardUno) and the [Sparkfun version of the USB shield](https://www.sparkfun.com/products/9947).

##Step 1: Buy and assemble the parts
Once you get your Arduino Uno R3 and your Sparkfun USB shield, you'll have to do a little bit of soldering. You'll have to buy [header pins](https://encrypted.google.com/search?q=header%20pins#hl=en&tbm=shop&sclient=psy-ab&q=break+away+headers+straight&oq=break+away+headers+straight&gs_l=serp.3...10032.11050.0.11264.9.9.0.0.0.0.126.766.8j1.9.0...0.0...1c.1.11.psy-ab.9MXiUHZNQqY&pbx=1&bav=on.2,or.r_cp.r_qf.&fp=35123e1e99d813f9&biw=1244&bih=819) and [solder them to the holes on the USB host shield](https://www.youtube.com/watch?feature=player_detailpage&v=w9Ru2k_K-4s#t=186s).

After soldering, your shield will look like this:

![Soldered header pins](https://dl.dropboxusercontent.com/u/5135185/blog/soldered-headers.jpg)

Then, you'll have to attach your shield to your Arduino board. The picture below shows how to dovetail the boards together. You mush push the shield all the way against the Arduino, so the metal parts of the headers are all covered.

![Dovetail between USB shield and Arduino](https://dl.dropboxusercontent.com/u/5135185/blog/dovetail-boards.jpeg)

*__Note__: Sparkfun's USB shield comes with an on-off switch on the top of the board. Make sure that the switch is on before continuing.*

##Step 2: uploading the Dvorany code to the Arduino
* If you don't have the Arduino SDK, you must [install it](http://arduino.cc/en/Guide/HomePage);
* Then you have to download the [USB Host Shield library](https://github.com/felis/USB_Host_Shield/) and [install it as a library on your Arduino SDK](http://arduino.cc/en/Guide/Libraries);
* After that, you must clone the [Dvorany source code](https://github.com/leocadiotine/Dvorany);
* Finally, go to the Dvorany project, open the dvorany/dvorany.ino file on the Arduino app and click *upload*.

##Step 3: flashing the custom firmware to the Arduino
The USB port on the Arduino Uno is used, by default, to upload code to the board. But we want the Arduino to act like a USB input device, so we need to flash a custom firmware to change the default behaviour of the port.

###3a: Install DFU Programmer
To upload the new firmware to the Arduino, we're going to use Atmel USB DFU Programmer. you must [download and install it](http://sourceforge.net/projects/dfu-programmer/files/dfu-programmer/0.6.0/).

###3b: Put the Arduino in DFU mode
To be able to upload the firmware to your Arduino, you must first put it in DFU mode. To do that, plug your Arduino to your USB port and briefly connect the ground and reset pins on the ISP header, just like the picture below:

![Put Arduino in DFU mode](https://dl.dropboxusercontent.com/u/5135185/blog/arduino-dfu.jpg)

When the leds blink, you can undo the connection.

###3c: Upload the new firmware
Open the terminal, `cd` to the Dvorany source code folder and run the following commands:

```
dfu-programmer atmega16u2 erase
dfu-programmer atmega16u2 flash Arduino-keyboard-0.3.hex 
dfu-programmer atmega16u2 reset
```

##And, you're done!
Unplug your Arduino, plug the USB keyboard to the host shield and plug your Arduino back again. Now you can profit and use <b>Dvor</b>ak <b>Any</b>where!

![Dvorany](https://dl.dropboxusercontent.com/u/5135185/blog/Dvorany.JPG)