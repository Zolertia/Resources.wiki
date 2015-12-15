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

## How does networking works?

![](http://www.ti.com/lsds/media/images/wireless_connectivity/20979_6LowPan_mesh.jpg)

The RE-Mote automatically creates a self-healing wireless mesh network, addressable over IPv6 on top of 6LoWPAN.  This allows to connect to traditional IP-based networks over TCP/UDP, like other WiFi or Ethernet connected device would do, consuming 300 times less power than any WiFi device.

One benefit of being an IPv6 capable device is to be able to use protocols such as [CoAP](http://coap.technology/), [LWM2M](https://en.wikipedia.org/wiki/OMA_LWM2M) and [MQTT](http://mqtt.org/), the very protocols nowadays used for most Internet of Things Cloud-based applications.  IPv6 addresses gives devices a global unique address, allowing to use `pings` to check if your device is online, run a `webserver` on the RE-Mote and read data from any web browser, and more.

The mesh extends the range by allowing devices to help each other by relaying each other’s messages.  This also ensures reliability as if one known route disappears, a given RE-Mote can find a new route and heal the network, no need to manually configure static routes.

Read more about this in the following links:

* [6LoWPAN demystified](http://www.ti.com/lit/wp/swry013/swry013.pdf), written by Texas Instruments
* [Why a Mesh?](http://www.thingsquare.com/blog/articles/the-mesh/), by our partners at Thingsquare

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

The RE-Mote in its current Revision A has the following pin-out:

![RE-Mote pin-out (front)](https://github.com/contiki-os/contiki/blob/master/platform/zoul/images/remote-pinout-front.png)
![RE-Mote pin-out (back)](https://github.com/contiki-os/contiki/blob/master/platform/zoul/images/remote-pinout-back.png)

### [Technical documentation](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation)

This section includes technical documentation such as the datasheet, schematics and others.  Click on the title or [here](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation) to browse the available documents.  If you miss any other document, please drop us an email at <support@zolertia.io>

### Specific guides

* [Enable dual radio support](https://github.com/Zolertia/Resources/wiki/RE-Mote-2.4GHz-dual-antenna): learn how to mount a ceramic chip antenna or an U.Fl connector, to use both 2.4GHz and 868/915MHz radios at the same time.