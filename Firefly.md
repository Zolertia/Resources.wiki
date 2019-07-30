# Zolertia Firefly platform

The Firefly is a breakout board designed to inspire, build and develop from scratch any Internet of Things application.

[![](http://i.imgur.com/zWbFzRu.jpg)](http://i.imgur.com/zWbFzRu.jpg)

It exposes the most basic Zoul features, sporting only the most down-to-core features to work with the Zoul, providing the following:

* ARM Cortex-M3 with 512KB flash and 32KB RAM (16KB retention), 32MHz.
* ISM 2.4-GHz IEEE 802.15.4 & Zigbee compliant.
* ISM 868-, 915-, 920-, 950-MHz ISM/SRD Band.
* On-board printed PCB sub-1GHz antenna, ceramic antenna for 2.4GHz interface. Alternatively u.FL for sub-1GHz external antenna.
* AES-128/256, SHA2 Hardware Encryption Engine.
* ECC-128/256, RSA Hardware Acceleration Engine for Secure Key Exchange.
* Compatible with breadboards and protoboards.
* On-board CP2104/PIC to flash over PCB USB.
* User and reset buttons.
* RGB LED to allow more than 7 colour combinations.
* Small form factor (68x25mm) including USB.
* The Firefly can be seen as the "small brother" of the RE-Mote, with a slick design and a lower cost.

To work out of the box, the firefly includes a PCB antenna for the Sub-1GHz interface, as well as 2 x u.Fl connectors for 2.4GHz and sub-1GHz external antennas.

The firefly can be programmed and debugged over JTAG and USB. The board has a CP2104 USB to serial converter with a PIC, it allows to program the CC2538 without having to manually to put the device in bootloader mode.

## Other features
![](http://i.imgur.com/FzEvMmO.jpg) 

* [X] Two radios to use both residential/indoor and long-range applications. The maximum range is between 100 meters and 20 km, with highly configurable radio parameters such as modulation, data rate, transmission power, etc.

* [X] Two radios (short and long range), compatible with existing and trending protocols such as [Thread](http://threadgroup.org), but you can also develop your own applications on top of very well supported protocols like [6LoWPAN](https://en.wikipedia.org/wiki/6LoWPAN) and [IEEE 802.15.4](https://en.wikipedia.org/wiki/IEEE_802.15.4), without vendor restrictions or licenses

* [X] Increased security with on-board hardware security (SHA2, AES-128/256, ECC-128/256 and RSA for secure key exchange)

* [X] Available interfaces and connectors to plug-in directly any different sensors (analogue and digital)

* [X] Supports 3.3VDC, 2xAA/AAA batteries or Coin Cell if using a battery holder

[![](http://i.imgur.com/9WOjGtH.jpg)](http://i.imgur.com/9WOjGtH.jpg)

## What do I need to start working with the Firefly?

Only a few steps are required to start working:

* [X] [Get your favourite Operative System source code](https://github.com/Zolertia/Resources/wiki/Get-the-Code)
* [X] [Install the magic to compile your code](https://github.com/Zolertia/Resources/wiki/Toolchain-and-tools)
* [X] [USB cable not needed to start!](https://github.com/Zolertia/Resources/wiki/Program-the-Zolertia-platforms)

## Firefly pin-out
The new Firefly in this current version A1 has the following pin-out
[![](http://i.imgur.com/m2acovV.png?1)](http://i.imgur.com/m2acovV.png?1)

## 3D Enclosure
We introduce a 3D design for the Firefly board.

![](https://imgur.com/a/Wb72SV7)(https://imgur.com/a/Wb72SV7)

[![](https://imgur.com/a/Wb72SV7.jpg)](https://imgur.com/a/Wb72SV7.jpg)


You can download the files [here](https://github.com/Zolertia/Resources/tree/master/Firefly/Hardware/Revision%20A/3D)

## Firefly on-board connectors pin-out

The Zolertia platforms uses the [Molex 5-pin WM4903-ND male header connector](http://datasheets.globalspec.com/ds/5843/DigiKey/6D12815C-098E-40A3-86A0-22A3C50B75BA) to connect digital sensors based on I2C and SPI protocols, as well as other sensors or actuators you may need to connect.  The pins are 2.54 mm spaced and the connector has the following pin-out:

![](http://i.imgur.com/2DZ17PV.png) 
![](http://i.imgur.com/Cqv8Qwv.jpg?1)

The Firefly also has available an ADC1 (3,3V) port that can be used with the [Molex 3-pin WM4901-ND male header connector](http://www.digikey.es/product-detail/en/0705530002/WM4901-ND/114955), providing the normally used `GND` and `VCC` pins to connect analogue sensors. The pins are 2.54 mm spaced and the connector has the following pin-out:

![](http://i.imgur.com/vh7aYVk.jpg?1)
![](http://i.imgur.com/OtLW1dl.png?2)

Note that some sensors and devices (like the ones from Grove) have a different pin spacing.  You can either solder your own wiring, or purchase ready to use [cables compatible with Grove digital and analogue cables](http://zolertia.io/store?field_product_catelog_tid=4).

### Datasheet

The datasheet is available for download [Here](https://github.com/Zolertia/Resources/tree/master/Firefly/Hardware/Revision%20A/Datasheets)

### Specific guides

* [Program a 6lbr border router](https://github.com/Zolertia/Resources/wiki/6lbr)
* [Enabling external antennas on the Firefly](Firefly-revision-A-external-antennas)
