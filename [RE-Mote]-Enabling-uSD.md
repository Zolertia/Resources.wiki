# Enabling the micro-SD holder on the RE-Mote revision B

A production batch of the `RE-Mote revision B` has been manufactured enabling as default the `PA6` and `PA7` pins as ADC/AINx channels, whereas the expected would be to connect to `USD_SEL` and `USD_CSN` to enable the Micro-SD card holder.  The following instructions explain how to identify if the Micro-SD is enabled or not in your `RE-Mote revision B`, and how to configure one way or another, in case you also would prefer to use these pins as additional ADC input channels or input voltage references.

The `RE-Mote revision B` schematics can be found [Here](https://github.com/Zolertia/Resources/tree/master/RE-Mote/Hardware/Revision%20B/Datasheets)

If you want use this pins for this purpose only need solder a 0R resistor in R33 and R26

## R33 (Zoul layer)
[![](http://i.imgur.com/xh0co3D.jpg?1)](http://i.imgur.com/xh0co3D.jpg?1)

If you don't have a 0603 0R resistor can place a drop of tin instead.

[![](http://i.imgur.com/yexwWjM.jpg?1)](http://i.imgur.com/yexwWjM.jpg?1)

## R26 (Buttons layer)
[![](http://i.imgur.com/sOAKq6Y.jpg?1)](http://i.imgur.com/sOAKq6Y.jpg?1)

[![](http://i.imgur.com/etCDhms.jpg)](http://i.imgur.com/etCDhms.jpg)