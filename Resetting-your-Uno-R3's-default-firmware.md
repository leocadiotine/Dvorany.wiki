If you want to be able to upload code again to your Arduino, you must re-flash the default firmware. This page contains instructions on how to do it.

##Step 1: Download the correct firmware
* Download (or clone) the [Arduino source code from Github](https://github.com/arduino/Arduino);
* Open the Terminal and `cd` to the `hardware/arduino/firmwares/atmegaxxu2/arduino-usbserial` subfolder;

##Step 2: Flash the firmware to your Arduino
*This tutorial assumes that you have DFU Programmer installed and know how to put your Arduino in DFU mode. Instructions on how to do this can be found [here](https://github.com/leocadiotine/Dvorany/wiki/How-to-create-your-Dvorany).*

* Put your Arduino in DFU mode;
* Run the following commands on your already open Terminal window:

```
dfu-programmer atmega16u2 erase
dfu-programmer atmega16u2 flash Arduino-usbserial-atmega16u2-Uno-Rev3.hex
dfu-programmer atmega16u2 reset
```
_Note: if you get the (very misleading) error `dfu-programmer: no device present.`, running the commands as root should remedy that._

Unplug your Arduino and plug it back again. Now it's back to the factory settings and you can upload code to it.