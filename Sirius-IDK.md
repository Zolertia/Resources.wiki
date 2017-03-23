# Zolertia Sirius IDK platform

[![](http://i.imgur.com/i5LPJjy.jpg)](http://i.imgur.com/i5LPJjy.jpg)

The Sirius IDK (Industrial Development Kit) has been designed for a wide range of industrial applications, targeting the following verticals:

* Lighting control
* Preventive maintenance
* Remote monitoring and control
* Wire replacement

This Board has a [Zoul](https://github.com/Zolertia/Resources/wiki/The-Zoul-module) and provides the following features:

* 0-10V driver for dimming control (lighting)
* Master/slave [DALI](http://www.dali-ag.org/) driver
* Communication over RS-485
* Isolated output over photo-couple.
* Isolated Relay, up to 5A/277VAC
* Bluetooth Low Energy (BLE 4.2)
* IEEE 802.15.4 dual band radios (2.4GHz and 868/915MHz)
* External 4Mbit memory up 104Mbps.
* Real Time Clock and Calendar with retention
* On-board CP2104/PIC to flash over USB.
* [mikroBus](http://www.mikroe.com/mikrobus/) compatible
* Form factor compatible with DIN rail box
* Wide range DC Power input 7-60V.

The Sirius can be programmed and debugged over JTAG and USB. The board has a CP2104 USB to serial converter with a PIC, it allows to program the CC2538 without having to manually to put the device in bootloader mode.

## Sirius pin-out

[![](http://i.imgur.com/b6LQag4.jpg)](http://i.imgur.com/b6LQag4.jpg)

## Sirius on board connectors

The Zolertia Sirius IDK uses the [Conexcon BCEK500V](http://www.conexcon.com/PDF/BRW33.pdf) connector, (JP4 and JP5) this connector supports wire from 12 to 24 AVG.

Support for MikroElectronika mikroBUs and their boards.

The Sirius IDK include a RP-SMA for 2.4GHz and SMA for Sub-GHz, and a 2.4Ghz PCB antenna for the BLE interface.

## Radio features

* ISM 2.4-GHz IEEE 802.15.4 & Zigbee compliant.
* Bluetooth low energy 4.2 & IEEE 802.15.4 PHY and MAC
* ISM 868-, 915-, 920-, 950-MHz ISM/SRD Band.
* On-board printed PCB sub-1GHz antenna, ceramic antenna for 2.4GHz interface. Alternatively u.FL for sub-1GHz external antenna.
* AES-128/256, SHA2 Hardware Encryption Engine.
* ECC-128/256, RSA Hardware Acceleration Engine for Secure Key Exchange.

## Technical documentation

This section includes technical documentation such as the datasheet, schematics and others.  Click [here](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation) to browse the available documents.  If you miss any other document, please drop us an email at <support@zolertia.io>

## Datasheet

To do.

### Other information
Dali demostration:

[![Dali demostration](http://i.imgur.com/SlAfXbM.jpg?1)]
(https://www.youtube.com/watch?v=_ExlKGx7OTU)

[Get Code](https://github.com/Zolertia/Resources/wiki/Get-the-Code)

[Quickstart Guide](https://github.com/Zolertia/Resources/wiki/Getting-Started-with-Zolertia-products)

Diferents communication Protocols:
* [Thread](http://threadgroup.org)
* [6LoWPAN](https://en.wikipedia.org/wiki/6LoWPAN)
* [IEEE 802.15.4](https://en.wikipedia.org/wiki/IEEE_802.15.4)

Diferents open source Operative Systems :
* [Contiki](http://contiki-os.org/)
* [RIOT](http://www.riot-os.org/)
* [OpenWNS](https://openwsn.atlassian.net/wiki/pages/viewpage.action?pageId=688187)(in progress)