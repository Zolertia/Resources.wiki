# 6lbr support for the Zoul Ethernet Gateway

A 6LoWPAN Border Router connects your 6LoWPAN devices to the Internet and is responsible for handling traffic to and from the IPv6/IPv4 and 802.15.4 interfaces. [6LBR](http://cetic.github.io/6lbr/) is a deployment-ready solution for border routers, developed by [CETIC](https://github.com/cetic)

![](https://github.com/cetic/6lbr/wiki/images/6lbr-top-medium.png)

Support for [Zolertia Zoul module and based-platforms](https://github.com/Zolertia/Resources/wiki) in [6lbr](http://cetic.github.io/6lbr/) is now [mainstream](https://github.com/cetic/6lbr/pull/160).  In an upcoming 1.4.0 release it will be officially featured.

The [21/04/2016 Snapshot](https://github.com/cetic/6lbr/wiki/Snapshot-changelog#snapshot-21-04-2016) features full Zoul support, for the RE-Mote, Firefly and most importantly the Zolertia IoT Gateway.

**Status: Currently support for the 2.4GHz radio interface is fully working.  Support for the 868/915MHz interface is currently under work.**

## Zolertia Orion ethernet router support

The [[Zolertia Orion ethernet router | Orion]] comes prepared to deploy 6loWPAN IPv4/IPv6 applications easily, featuring a [Zoul](https://github.com/Zolertia/Resources/wiki/The-Zoul-module), the widely used ENJ28J60 and support for [Active POE (Power over Ethernet)](https://en.wikipedia.org/wiki/Power_over_Ethernet), so just plug and play without extra power cabling.

Orion has built-in USB support, allowing to use its micro-USB to flash and debug your applications without any external devices.  It is possible also to power the Ethernet IoT Gateway over this micro USB port.

![](http://i.imgur.com/nkCFuuK.jpg)


### Flashing the 6LBR router application

Clone 6lbr repository if you don't have it already

````
git clone --recursive https://github.com/cetic/6lbr.git
cd 6lbr
git submodule update --init
git checkout develop
````

And compile/flash the 6LBR application to the Orion.

````
cd examples/6lbr
make TARGET=zoul CETIC_6LBR_ROUTER=1 WITH_WEBSERVER=1 cetic-6lbr.upload
````

The following should appear on your screen:

````
  CC        ./6lbr/mac-wrapper.c
  CC        ./6lbr/ip64-eth-driver.c
  LD        cetic-6lbr.elf
arm-none-eabi-objcopy -O binary --gap-fill 0xff cetic-6lbr.elf cetic-6lbr.bin
Flashing /dev/ttyUSB1
Opening port /dev/ttyUSB1, baud 460800
Reading data from cetic-6lbr.bin
Connecting to target...
    Target id 0xb964, CC2538
Erasing 524288 bytes starting at address 0x200000
    Erase done
Writing 516096 bytes starting at address 0x202000
    Write done                                
Verifying by comparing CRC32 calculations.
    Verified (match: 0xb71595d3)
````

If not then check [[these instructions | Program-the-Zolertia-platforms#flashing-my-zolertia-devices]].  As 6LBR's version of the [cc2538-bsl](https://github.com/JelmerT/cc2538-bsl) might be behind Contiki's, you could either clone the tool repository in a different location and flash the binary manually, or you could put Orion manually in flashing mode, as described in the given link.

If you open a connection via `putty` or `minicom` you should see the following after the device has been flashed, and restarted:

````
Contiki-contiki-base-develop-20170120-2247-g0adf51e
Zolertia Orion Ethernet Router
CC2538: ID: 0xb964, rev.: PG2.0, Flash: 512 KiB, SRAM: 32 KiB, AES/SHA: 1, ECC/RSA: 1
System clock: 16000000 Hz
I/O clock: 16000000 Hz
Reset cause: WDT
Rime configured with address 00:12:4b:00:06:0d:67:ec
 Net: sicslowpan
 MAC: CSMA
 RDC: nullrdc
NOTICE: 6LBR: Starting 6LBR version 1.5.x (Contiki-contiki-base-develop-20170120-2247-g0adf51e)
INFO: NVM: Reading 6LBR NVM
INFO: NVM: NVM Magic : 2009
INFO: NVM: NVM Version : 5
NOTICE: 6LBR: Log level: 30 (services: ffffffff)
INFO: ETH: ENC28J60 init
INFO: ETH: Eth MAC address : 06:00:06:0d:67:ec
INFO: ENC: resetting chip
INFO: ETH: ENC-28J60 Process started
INFO: LLSEC: Using 802.15.4 framer
INFO: LLSEC: Using 'nullsec' llsec driver
INFO: 6LBR: Tentative local IPv6 address fe80::212:4b00:60d:67ec
INFO: 6LBR: Tentative global IPv6 address (WSN) fd00::212:4b00:60d:67ec
INFO: 6LBR: Tentative global IPv6 address (ETH) bbbb::100
INFO: 6LBR: RA Daemon enabled
INFO: 6LBR: Checking addresses duplication
INFO: NVM: Flashing 6LBR NVM
INFO: 6LBR: Configured as DODAG Root fd00::212:4b00:60d:67ec
INFO: 6LBR: Starting IP64
Starting DHCPv4
INFO: 6LBR: Starting as RPL ROUTER
INFO: HTTP: Starting webserver on port 80
INFO: NODECFG: Node Config init
INFO: UDPS: UDP server started
INFO: DNS: DNS proxy started
INFO: 6LBR: CETIC 6LBR Started
INFO: 6LBR: Set IPv4 address : 192.168.1.4
````
