
# Zolertia Antares outdoor Gateway 

[![](http://i.imgur.com/rgSYw3L.jpg)](http://i.imgur.com/rgSYw3L.jpg)

The Antares Gateway is a complete 6LoWPAN base on Linux on Intel Edison embedded system providing the following features:

* High-speed dual core processing unit
* Integrated dual-band 2.4GHz and 5GHz Wifi* and Bluetooth* low energy
* Yocto Linux* distribution 
* 3xUSB PORTS
* RTC with Supercapacitor retention 
* External uSD storage 

This devices has a Zolertia [Firefly](https://github.com/Zolertia/Resources/wiki/Firefly) and provides next features:

* direct USB Serial communication with Intel Edison
* USB powered
* ISM 2.4GHz IEE 802.15.4 & Zigbee compliant
* ISM 868-, 915-, 920-, 950-MHz ISM/SRD Band
* On-board printed PCB sub1GHz antenna, ceramic antenna for 2.4GHz interfaz. Alternatively u.Fl for external outdoor antenna

## Power supply possibilities

The Antares Outdoor Gateway has a diferents inputs for a differents applications 

* 115-230VAC overcurrent and overvoltage protection and external switch
* 7-20VDC over Jack 5.5mm or faston (recommended 12V)
* PoE 802.3at for reduce wires
* Include a battery charger, in case of blackout Edison detects and can provide this information to IoT cloud platform and umount correctly the devices if can be damage because of this problem.

230VAC connection:

[![](http://i.imgur.com/juQVyBS.jpg?1)](http://i.imgur.com/juQVyBS.jpg?1)
Pin-out switch:

| AC line| Switch | Antares |
| :------- | :--------: | :--------: |
| L | 1 | --- |
| --- | 2 | JP11 |
| N | 4 | JP13 | 
| --- | 5 | --- |
| Earth | --- | JP12 | 
[![](http://i.imgur.com/UYxNSb3.jpg)](http://i.imgur.com/UYxNSb3.jpg)


For quick view if the board is correct supplied have two status leds for both internal supply.

Supplied by 12V on VDC input: (White +12V, Black GND):

[![](http://i.imgur.com/DpEhV2r.jpg)](http://i.imgur.com/DpEhV2r.jpg)

***
## Communication with Intel Edison

Log over a console terminal or via SSH to Antares. To access over the Edison serial port, you will need a serial to USB converter, such as the CP210X USB 2.0 to TTL UART.
For this proposal we use the [CP2104](http://www.digikey.es/product-detail/es/CP2104-MINIEK/336-2613-ND/4490531?WT.mc_id=IQ_9202_G_pla4490531&wt.srch=1&wt.medium=cpc&WT.srch=1&mkwid=s&pcrid=110703577517&pkw=&pmt=&pdv=c) USB to UART bridge. Connect directly on JP10.

[![](http://i.imgur.com/Ne89PSC.jpg?1)](http://i.imgur.com/Ne89PSC.jpg?1)

| Antares JP10 | CP2104|
| :------- | :--------: |
 GND | GND 
 TXD | RXD 
 RXD | TXD 
***

## Technical documentation

This section includes technical documentation such as the datasheet, schematics and others.  Click [here](https://github.com/Zolertia/Resources/wiki/Zolertia-Technical-documentation#the-re-mote-platform-documentation) to browse the available documents.  If you miss any other document, please drop us an email at <support@zolertia.io>

## Datasheet

To do.

### Other information

[Get Code](https://github.com/Zolertia/Resources/wiki/Get-the-Code)

[Sparrow Application Layer and Tool](https://github.com/Zolertia/Resources/wiki/Sparrow)

[Getting started](https://github.com/Zolertia/Resources/wiki/Getting-Started-with-Zolertia-products)

Diferents communication Protocols:
* [Thread](http://threadgroup.org)
* [6LoWPAN](https://en.wikipedia.org/wiki/6LoWPAN)
* [IEEE 802.15.4](https://en.wikipedia.org/wiki/IEEE_802.15.4)

Diferents open source Operative Systems :
* [Contiki](http://contiki-os.org/)
* [RIOT](http://www.riot-os.org/)
* [OpenWNS](https://openwsn.atlassian.net/wiki/pages/viewpage.action?pageId=688187)(in progress)