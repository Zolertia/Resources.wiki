# Thingsquare
[![](http://i.imgur.com/vEW55Wh.png?1)](http://i.imgur.com/vEW55Wh.png?1)

## What do I need?
To build the application you will need:

* At least one [Zolertia RE-Mote](https://github.com/Zolertia/Resources/wiki/RE-Mote)
* An [Orion Router](https://github.com/Zolertia/Resources/wiki/Orion) 
* [IOS](https://itunes.apple.com/us/app/thingsquare/id988476415?ls=1&mt=8)/[Android](https://play.google.com/store/apps/details?id=com.thingsquare.demo&utm_source=global_co&utm_medium=prtnr&utm_content=Mar2515&utm_campaign=PartBadge&pcampaignid=MKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1) device and download [Thingsquare app](http://www.thingsquare.com/docs/demo-mode/)
* [Contiki](https://github.com/contiki-os/contiki) repository or [cc2538-bsl](https://github.com/JelmerT/cc2538-bsl) 

## Downloads

Select Zolertia RE-Mote device and Zolertia Orion Router.
And select Frequency band.
The frequency band depends on the application.

### 2.4GHz

The 2.4Ghz technology for middle edge range designed to in-door. This band it's a worldwide band. 

### SubGHz

The SubGHz technology is recommended for more long range than 2.4GHz.
If it's your choice, select 868MHz for Europe and 915MHz for EEUU.

[![](http://i.imgur.com/i52xmC0.jpg)](http://www.thingsquare.com/download/)

## Program devices

Program our image on Orion router using:

````
../contiki$ python tools/cc2538-bsl/cc2538-bsl.py -e -w -v -a 0x00200000 -b 460800 -p /dev/ttyUSB0 ../../../orion-868mhz.bin 
````

Changing directories. The output are similar than:

````
Opening port /dev/ttyUSB0, baud 460800
Reading data from ../../../orion-868mhz.bin
Firmware file: Raw Binary
Connecting to target...
CC2538 PG2.0: 512KB Flash, 32KB SRAM, CCFG at 0x0027FFD4
Primary IEEE Address: 00:12:4B:00:06:0D:68:12
Erasing 524288 bytes starting at address 0x00200000
    Erase done
Writing 524288 bytes starting at address 0x00200000
Write 16 bytes at 0x0027FFF0F8
    Write done                                
Verifying by comparing CRC32 calculations.
    Verified (match: 0xb038bca9)
````

In case of RE-Mote is the same but only need change the name of binary
````
../contiki$ python tools/cc2538-bsl/cc2538-bsl.py -e -w -v -a 0x00200000 -b 460800 -p /dev/ttyUSB0 ../../../remote-868mhz.bin 
````
 
Plug Ethernet cable and supply by PoE or USB.
RE-Mote can by supplied by USB or internal Battery

Now open App and connect device on the same network than Orion Router, go to Nearby Devices.
Apears like that:
[![](http://i.imgur.com/DrkAZUv.jpg?1)](http://i.imgur.com/DrkAZUv.jpg?1)

We will invite nearby devices, given the RE-Mote is connected.

[![](http://i.imgur.com/cxvwIJV.png?1)](http://i.imgur.com/cxvwIJV.png?1)

Waiting... and pairing automatically.
[![](http://i.imgur.com/cookEIa.jpg?1)](http://i.imgur.com/cookEIa.jpg?1)
