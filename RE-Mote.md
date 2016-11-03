# Zolertia RE-Mote platform

The RE-Mote is a hardware development platform designed jointly with universities and industrial partners, in the frame of the European research project [RERUM (REliable, Resilient and secUre IoT for sMart city applications)](https://ict-rerum.eu/).  The RE-Mote aims to fill the gap of existing IoT platforms lacking an industrial-grade design and ultra-low power consumption, yet allowing makers and researchers alike to develop IoT applications and connected products.

![](http://i.imgur.com/IbjCpd7.jpg)

The platform is based in the Texas Instruments CC2538 ARM Cortex-M3 system on chip (SoC), with an on-board 2.4 GHz IEEE 802.15.4 RF interface, running at up to 32 MHz with 512 KB of programmable flash and 32 KB of RAM, bundled with a Texas Instruments CC1200 868/915 MHz RF transceiver to allow dual band operation.

## RE-Mote features

The RE-Mote in a nutshell packs:

* ISM 2.4-GHz IEEE 802.15.4 & Zigbee compliant radio.
* ISM 863-950-MHz ISM/SRD band IEEE 802.15.4 compliant radio.
* ARM Cortex-M3 32 MHz clock speed, 512 KB flash and 32 KB RAM (16 KB retention)
* AES-128/256, SHA2 Hardware Encryption Engine
* ECC-128/256, RSA Hardware Acceleration Engine for Secure Key Exchange
* User and reset button
* Consumption down to 150 nA using the shutdown mode.
* Programming over BSL without requiring to press any button to enter bootloader mode.
* Built-in battery charger (500 mA), facilitating Energy Harvesting and direct connection to Solar Panels and to standards LiPo batteries.
* Wide range DC Power input: 3.3-16 V.
* Small form-factor (73 x 40 mm).
* MicroSD (over SPI).
* On board RTCC (programmable real time clock calendar) and external watchdog timer (WDT).
* Programmable RF switch to connect an external antenna either to the 2.4 GHz or to the Sub 1 GHz RF interface through the RP-SMA connector.
* Supported in Open Source Operative Systems as [Contiki](http://contiki-os.org/), [RIOT](http://www.riot-os.org/) and [OpenWSN](https://openwsn.atlassian.net/wiki/pages/viewpage.action?pageId=688187) (in progress).

## What does the above means? what can I do with the RE-Mote?

![](http://i.imgur.com/uIm0m3j.png)

All sort of cool stuff! from building a fast prototype to watering your garden automatically to scale your very own connected product into the mass market in no time! how? by having the required components to fasten your development bundled in a single board:

* [X] Two radios to use both residential/indoor and long-range applications. The maximum range is between 100 meters and 20 km, with highly configurable radio parameters such as modulation, data rate, transmission power, etc.

* [X] Two radios (short and long range), compatible with existing and trending protocols such as [Thread](http://threadgroup.org) and [SIGFOX](http://www.sigfox.com/en), but you can also develop your own applications on top of very well supported protocols like [6LoWPAN](https://en.wikipedia.org/wiki/6LoWPAN) and [IEEE 802.15.4](https://en.wikipedia.org/wiki/IEEE_802.15.4), without vendor restrictions or licenses

* [X] Ultra-low power operation, ranging from 1uA to 150nA, what does this mean? you can power your application theoretically for more than 10 years, do the math: a pair of 2xAA batteries has a 2300mAh capacity

* [X] External storage over a micro SD card, to easily store and retrieve your data

* [X] Battery charging, use rechargeable [LiPo batteries](https://en.wikipedia.org/wiki/Lithium_polymer_battery) without ANY external component.  Directly power with solar panels and other energy harvesting methods.  You can also recharge the batteries while the RE-Mote is connected over the USB

* [X] Increased security with on-board hardware security (SHA2, AES-128/256, ECC-128/256 and RSA for secure key exchange)

* [X] Industrial-grade robustness with an external watchdog timer to ensure the application runs without interruption, recovering from faults

* [X] Real Time clock capabilities to develop applications based on real time information, like putting your devices to sleep and wake up every 5 minutes to send data only

* [X] Available interfaces and connectors to plug-in directly any different sensors (analogue and digital)

* [X] Supported in Open Source operative systems! benefit from a wide-world community of developers (working in Universities, research centres and developing the latest advancements in IoT), develop your application on top of well-proven and supported libraries and features.

## Supported Operative systems

The RE-Mote platform (current Revision A) has been successfully ported to the following Operative Systems:

* [Contiki OS](https://github.com/contiki-os/contiki/tree/master/platform/zoul)
* [RIOT OS](https://github.com/RIOT-OS/RIOT/tree/master/boards/remote)

A current [OpenWSN port](https://github.com/alignan/openwsn-fw/tree/pull/remote-update) is currently under work.

## What do I need to start working with the RE-Mote?

Only a few steps are required to start working:

* [X] [Get your favourite Operative System source code](https://github.com/Zolertia/Resources/wiki/Get-the-Code)
* [X] [Install the magic to compile your code](https://github.com/Zolertia/Resources/wiki/Toolchain-and-tools)
* [X] [Just a micro USB cable and start programming!](https://github.com/Zolertia/Resources/wiki/Program-the-Zolertia-platforms)

## Online documentation

Please find below more relevant information about your RE-Mote platform, such as the datasheet and pin-out, but also useful resources like specific how-to's and guides.

### RE-Mote pin-out

#### RE-Mote revision A pin-out

The RE-Mote in its current Revision A has the following pin-out:

[![RE-Mote pin-out (front)](http://i.imgur.com/r9jW4PO.png)](http://i.imgur.com/r9jW4PO.png)
[![RE-Mote pin-out (back)](http://i.imgur.com/vofrQdE.png)](http://i.imgur.com/vofrQdE.png)

#### RE-Mote revision B pin-out

[![RE-Mote pin-out (front)](http://i.imgur.com/PpWzzRJ.png)](http://i.imgur.com/PpWzzRJ.png)

### RE-Mote ports and connectors

![](http://i.imgur.com/TF21Hin.png)

![](http://i.imgur.com/J7aisKJ.png)

## RE-Mote on-board connectors pin-out

The RE-Mote uses the [Molex 5-pin WM4903-ND male header connector](http://datasheets.globalspec.com/ds/5843/DigiKey/6D12815C-098E-40A3-86A0-22A3C50B75BA) to connect digital sensors based on I2C and SPI protocols, as well as other sensors or actuators you may need to connect.  The pins are 2.54 mm spaced and the connector has the following pin-out:

![](http://i.imgur.com/2DZ17PV.png)
![](http://i.imgur.com/q7Hb7Y8.png)

The RE-Mote also has available 2 x ADC ports that can be used with the [Molex 3-pin WM4901-ND male header connector](http://www.digikey.es/product-detail/en/0705530002/WM4901-ND/114955), providing the normally used `GND` and `VCC` pins to connect analogue sensors.  Depending on the sensor power operation requirement you can use the ADC1 (3.3V) or the ADC3 (5V) (note that ADC2 is not exposed to a connector, but you can always solder a wire to it).  The pins are 2.54 mm spaced and the connector has the following pin-out:

![](http://i.imgur.com/vh7aYVk.jpg?1)
![](http://i.imgur.com/hybXKYb.png)

Note that some sensors and devices (like the ones from Grove) have a different pin spacing.  You can either solder your own wiring, or purchase ready to use [cables compatible with Grove digital and analogue cables](http://zolertia.io/store?field_product_catelog_tid=4).


### [Technical documentation](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation)

This section includes technical documentation such as the datasheet, schematics and others.  Click on the title or [here](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation) to browse the available documents.  If you miss any other document, please drop us an email at <support@zolertia.io>

#### Datasheet

The datasheet is available for download [Here](https://github.com/Zolertia/Resources/raw/master/RE-Mote/Hardware/Revision%20B/Datasheets/ZOL-RM0x-B%20-%20RE-Mote%20revision%20B%20Datasheet%20v.1.0.0.pdf)

### Specific guides

* [Program a 6lbr border router](https://github.com/Zolertia/Resources/wiki/6lbr)
* [Enable dual radio support](https://github.com/Zolertia/Resources/wiki/RE-Mote-2.4GHz-dual-antenna): learn how to mount a ceramic chip antenna or an U.Fl connector, to use both 2.4GHz and 868/915MHz radios at the same time.
* [Migrate your Z1 application to the RE-Mote](https://github.com/Zolertia/Resources/wiki/Migrate-From-Z1-to-RE-Mote): bring your app to the future.
* [Measure the CC2538 current consumption](https://github.com/Zolertia/Resources/wiki/RE-Mote-measure-CC2538-current)
* [Store a battery inside the RE-Mote enclosure](RE-Mote-LiPo-battery)

### Erratas

### Revision B
* [[Enable the Micro-SD or additional ADC channels | [RE Mote] Enabling uSD]]

#### Revision A
* [[Battery charging stops working | RE-Mote_revA_errata_battery_charging]]

### Enhancements in next Revision

* [From Revision A to Revision B](https://github.com/Zolertia/Resources/wiki/RE-Mote:-Enhancements-from-Rev.A-to-Rev.B)