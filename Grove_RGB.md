# Grove LCD display with RGB backlight

* Available at [Zolertia store](http://zolertia.io/product/lcd-rgb-backlight-0)
* Available at [Grove/Seeedstudio](http://www.seeedstudio.com/depot/grove-lcd-rgb-backlight-p-1643.html)

![LCD display with RGB backlight](http://i.imgur.com/JLejPY0.jpg)

## Technical details

* Input Voltage:5V
* Operating Current<60mA
* CGROM: 10880 bit
* CGRAM: 64*8 bit
* Colorful RGB Backlight
* Built-in English and Japanese fonts
* I2C communication, uses only two IOs
* Automatic power-on reset

## Available documentation (manufacturer)

* [LCD Datasheet](http://www.seeedstudio.com/wiki/images/0/03/JHD1214Y_YG_1.0.pdf)
* [RGB backlight datasheet](http://www.seeedstudio.com/wiki/images/1/1c/PCA9633.pdf)

## Libraries and examples

The Contiki sensor library can be found at `platform/zoul/dev/rgb-bl-lcd.c`, check out the most updated version in [Contiki repository](https://github.com/contiki-os/contiki/blob/master/platform/zoul/dev/rgb-bl-lcd.c).

![](http://i.imgur.com/DsM2Xqw.jpg?1)

To test the LCD displayfollow the next steps

1. [Grab Contiki and prepare the development setup](https://github.com/Zolertia/Resources/wiki/RE-Mote#what-do-i-need-to-start-working-with-the-re-mote) (skip if you already have it)

2. Connect the LCD display to the RE-Mote using the 5-pin cable as shown in the photo above.  This is a 5-pin connector with 2.54 mm pitch spacing, if you are to connect using a different cable than the one provided, check out the [[RE-Mote pin-out | RE-Mote#re-mote-pin-out]] and the [[connector information | RE-Mote#re-mote-on-board-connectors-pin-out]].

3. Note the LCD works over 5V, you need to power the RE-Mote either by an external power supply or USB.  One way to power the LCD from the RE-Mote, use the `D+5.1` pin. as shown in the photo above.

3. Compile the test example and program the RE-Mote:

````
cd examples/zolertia/zoul
make test-lcd.upload
````

You should see:

![](http://i.imgur.com/1jNybET.gif)

For an extended example visit our hackster project showing [How to use the LCD display for open field distance tests](https://www.hackster.io/alinan/range-tests-made-easy-with-the-re-mote-and-lcd-6e78b3?ref=user&ref_id=5222&offset=0)

[![](http://i.imgur.com/gzTyQWh.png?1)](https://www.hackster.io/alinan/range-tests-made-easy-with-the-re-mote-and-lcd-6e78b3?ref=user&ref_id=5222&offset=0)