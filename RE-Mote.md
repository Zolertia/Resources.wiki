# Zolertia RE-Mote platform

The RE-Mote is a hardware development platform designed jointly with universities and industrial partners, in the frame of the European research project [RERUM (REliable, Resilient and secUre IoT for sMart city applications)](https://ict-rerum.eu/).  The RE-Mote aims to fill the gap of existing IoT platforms lacking an industrial-grade design and ultra-low power consumption, yet allowing makers and researchers alike to develop IoT applications and connected products.

The platform is based in the Texas Instruments CC2538 ARM Cortex-M3 system on chip (SoC), with an on-board 2.4 GHz IEEE 802.15.4 RF interface, running at up to 32 MHz with 512 KB of programmable flash and 32 KB of RAM, bundled with a Texas Instruments CC1200 868/915 MHz RF transceiver to allow dual band operation. The RE-Mote in a nutshell packs:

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
* Small form-factor (73 x 40 mms).
* MicroSD (over SPI).
* On board RTCC (programmable real time clock calendar) and external watchdog timer (WDT).
* Programmable RF switch to connect an external antenna either to the 2.4 GHz or to the Sub 1 GHz RF interface through the RP-SMA connector.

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