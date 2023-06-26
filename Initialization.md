# Uploading library to Pi Pico
## In order to use this library, first save the **neopixel.py** file on your Pi Pico.

This can be done in Thonny by opening _neopixel.py_ then click **File** and **Save as**.

![image](https://user-images.githubusercontent.com/61357777/178142155-4fa4475c-4aef-46d7-bf8b-7ae301d1be06.png)

After this a pop-up window will open. Here you select **Raspberry Pi Pico**.

![image](https://user-images.githubusercontent.com/61357777/178142226-a01357ae-6eee-46ca-b610-33a2c2e0630f.png)

In next window, make sure you name the file as **neopixel.py** then click **OK**.

![image](https://user-images.githubusercontent.com/61357777/178142301-a4f41e56-b1ef-4f37-8440-a83be1e357d6.png)

### At this point the library should be successfully uploaded to your Pi Pico device.

> Mind that if you save the library inside folder named /lib, it won't work due to clash with official micropython Neopixel implementation. That is why I recommend uploading in exactly the same way as above, or using other directory than lib.

# Using the library

To start using the library, you first need to import it with following line of code:

```
from neopixel import Neopixel
```

This imports the class from library that is used to control the led-strip.
But to use it, you need to instantiate the object of class with following line of code:

```
pixels = Neopixel(10, 0, 0, "RGBW")
```
This makes a class for 10 leds on state machine 0 and pin 0 with RGBW mode.

The class constructor accepts 5 arguments, out of which 3 are mandatory.
Following are arguments and their meaning in same order as the class accepts them:
* num_leds: number of leds on your led-strip
* state_machine: id of PIO state machine used
* pin: pin on which data line to led-strip is connected
* mode: [default: "RGB"] mode and order of bits representing the color value. This can be any order of RGB or RGBW (neopixels are usually GRB)
* delay: [default: 0.0001] delay used for latching of leds when sending data

---
Check [documentation](https://github.com/blaz-r/pi_pico_neopixel/wiki/Library-methods-documentation) for description of library functions.