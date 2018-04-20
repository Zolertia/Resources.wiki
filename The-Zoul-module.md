# The Zoul

The Zoul is a core module developed by Zolertia to target most Internet of Things (IoT) applications and products, providing a flexible and affordable module solution to integrate to most existing products and solutions, or ease the prototyping and production of new products in a short time.

![The Zoul module](https://i.imgur.com/QZUPJU4.png?1)
## Zoul Features

The Zoul is based on TI's CC2538 system on chip (SoC), featuring an ARM Cortex-M3 with 512KB flash, 32Kb RAM, double RF interface, and the following goodies:

* ISM 2.4-GHz IEEE 802.15.4 & Zigbee compliant.
* ISM 868-, 915-, 920-, 950-MHz ISM/SRD Band.
* AES-128/256, SHA2 Hardware Encryption Engine.
* ECC-128/256, RSA Hardware Acceleration Engine for Secure Key Exchange.
* Small form-factor of 16.78 x 30.89 mm.
* Prototype friendly, to fit on most prototyping boards (breadboard, etc.).
* Self-contained and EMI-protected module under a shield.
* The Zoul will be CE/FCC certified (2016) to allow a fast integration and short time to market for new products and solutions.

## Platforms based on the Zoul

![Zoul based platforms](https://i.imgur.com/4uV1aQg.png?1)

The Zoul module is actively used in Industrial and consumer projects, ranging from lighting control systems to monitoring applications in Agriculture, Smart Cities and Health Care.  To ease the research, developing and prototyping of your own applications, we have developed the following hardware platforms depending on your scope:

### [[The RE-Mote platform | RE-Mote]]

The **[[RE-Mote| RE-Mote]]** is an ultra-low power complete hardware development platform, packing years of experience and insight from [academic and industry partners](https://ict-rerum.eu), developed to be easy to use, flexible to fit most Internet of Things applications, and complete as it packs essential features, such as a battery charger (to be used with solar panels and alike energy harvesting options), RTCC (Real Time Clock Calendar), Micro SD and more.

![The RE-Mote platform](http://i.imgur.com/uIm0m3j.png)

The RE-Mote doesn't require any external programming tools, just connect an USB cable and start developing!

For more information about the RE-Mote [[Click Here | RE-Mote]]

### [[The Firefly breakout board | Firefly]]

The **[[Firefly]]** is an out-of-the-box Zoul implementation, packing only the essentials (RGB LEDs, buttons, programming over USB) to allow a down-to-core development, providing more available pins and peripherals for your application.

![Firefly breakout](http://i.imgur.com/VbcZXRX.png)
![Firefly breakout](https://i.imgur.com/Ka6YY2K.jpg?1)

The Firefly form factor allows to be used with breadboards, and fit most PCB designs.  The 831-928MHz printed PCB antenna allows operation without an external antenna, but the Firefly also provides 2 U.Fl connectors for cases external 2.4GHz and Sub-1GHz antennas are required.

For more information about the Firefly [[Click Here | Firefly]]

## Supported Operative systems

The RE-Mote platform (current Revision A) has been successfully ported to the following Operative Systems:

* [Contiki OS](https://github.com/contiki-os/contiki/tree/master/platform/zoul)
* [RIOT OS](https://github.com/RIOT-OS/RIOT/tree/master/boards/remote)

A current [OpenWSN](https://openwsn.atlassian.net/wiki/pages/viewpage.action?pageId=688187) port is currently under work.

## Online documentation

The Zoul documentation is available in this [GitHub repository](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation).  The information shown below is taken from the Zoul repository.

### Datasheet

The datasheet is available for download [Here](https://github.com/Zolertia/Resources/blob/master/Zoul/Hardware/Revision%20A/Datasheet/ZOL-ZOUL-A%20-%20Zoul%20revision%20A%20Datasheet%20v.1.0.1.pdf)

If you miss any other document, please drop us an email at <support@zolertia.io>

![Zoul dimensions](http://i.imgur.com/Gqj6Qjp.png)

### Zoul pin-out

[![Zoul pin-out (front)](http://i.imgur.com/0hxBlsz.png)](http://i.imgur.com/0hxBlsz.png)
[![Zoul pin-out (back)](http://i.imgur.com/RE44PnD.png)](http://i.imgur.com/RE44PnD.png)

### Design Reference and Libraries

Libraries are available to import the Zoul as a component in the following CAD programs:

* [Altium](https://github.com/Zolertia/Resources/tree/master/Zoul/Hardware/Revision%20A/Design/Footprints/Altium)
* [Eagle](https://github.com/Zolertia/Resources/tree/master/Zoul/Hardware/Revision%20A/Design/Footprints/Eagle/Zoul)
* [Fritzing](https://github.com/Zolertia/Resources/tree/master/Zoul/Hardware/Revision%20A/Design/Footprints/Fritzing)

A design reference is available both in the Datasheet (BOM, schematics, PCB) and also [online](https://github.com/Zolertia/Resources/tree/master/Zoul/Hardware/Revision%20A/Design/Reference%20Design).

A guide showing how to import The Zoul in Fritzing as a component is [available here](Fritzing).