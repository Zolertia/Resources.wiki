# Enabling the micro-SD holder on the RE-Mote revision B

A production batch of the `RE-Mote revision B` has been manufactured enabling as default the `PA6` and `PA7` pins as ADC/AINx channels, whereas the expected would be to connect to `USD_SEL` and `USD_CSN` to enable the Micro-SD card holder.  The following instructions explain how to identify if the Micro-SD is enabled or not in your `RE-Mote revision B`, and how to configure one way or another, in case you also would prefer to use these pins as additional ADC input channels or input voltage references.

The `RE-Mote revision B` schematics can be found [Here](https://github.com/Zolertia/Resources/tree/master/RE-Mote/Hardware/Revision%20B/Datasheets)

## Requirements

To use the Micro-SD you will need to solder two 0Ohm resistors, or just short-circuit the pads using a drop of tin.  Note as default the `RE-Mote revision B` have this resistors already mounted, and only a small batch of RE-Motes were dispatched without these.  Please check beforehand if the resistors shown next are already placed or not.

You can use the following resistors P/N: [ERJ-3GEY0R00V](http://www.digikey.com/product-detail/en/panasonic-electronic-components/ERJ-3GEY0R00V/P0.0GCT-ND/134711)

## Instructions

The next images show the position of the `R33` and `R26` 0Ohm resistors:

### R33/PA6 (on the side which has the Zoul and the micro-SD card holder)

The red sticker shown on the photos below is covering the micro-SD holder, to find the R33 resistor locate the Micro-SD holder first.

Placing the resistor:

[![](http://i.imgur.com/xh0co3D.jpg?1)](http://i.imgur.com/xh0co3D.jpg?1)

Short-circuiting instead:

[![](http://i.imgur.com/yexwWjM.jpg?1)](http://i.imgur.com/yexwWjM.jpg?1)

If you prefer to use `PA6` as an ADC input channel or ADC voltage reference, then desolder the above.

### R26/PA7 (on the side where the buttons are mounted)

Placing the resistor:

[![](http://i.imgur.com/sOAKq6Y.jpg?1)](http://i.imgur.com/sOAKq6Y.jpg?1)

Short-circuiting instead:

[![](http://i.imgur.com/etCDhms.jpg)](http://i.imgur.com/etCDhms.jpg)

If you prefer to use `PA7` as an ADC input channel or ADC voltage reference, then desolder the above.