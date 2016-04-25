# 6lbr support for the Zoul Ethernet Gateway

A 6LoWPAN Border Router connects your 6LoWPAN devices to the Internet and is responsible for handling traffic to and from the IPv6/IPv4 and 802.15.4 interfaces. [6LBR](http://cetic.github.io/6lbr/) is a deployment-ready solution for border routers, developed by [CETIC](https://github.com/cetic)

![](https://github.com/cetic/6lbr/wiki/images/6lbr-top-medium.png)

Support for [Zolertia Zoul module and based-platforms](https://github.com/Zolertia/Resources/wiki) in [6lbr](http://cetic.github.io/6lbr/) is now [mainstream](https://github.com/cetic/6lbr/pull/160).  In an upcoming 1.4.0 release it will be officially featured.

![](http://i.imgur.com/oIq79S2.png)

The [21/04/2016 Snapshot](https://github.com/cetic/6lbr/wiki/Snapshot-changelog#snapshot-21-04-2016) features full Zoul support, for the RE-Mote, Firefly and most importantly the Zolertia IoT Gateway.

**Status: Currently support for the 2.4GHz radio interface is fully working.  Support for the 868/915MHz interface is currently under work.**

## Zolertia Ethernet IoT gateway

The Zolertia Ethernet IoT (Internet of Things) gateway comes prepared to deploy 6loWPAN IPv4/IPv6 applications easily, featuring a [Zoul](https://github.com/Zolertia/Resources/wiki/The-Zoul-module), the widely used ENJ28J60 and support for [Active POE (Power over Ethernet)](https://en.wikipedia.org/wiki/Power_over_Ethernet), so just plug and play without extra power cabling.

The Ethernet IoT Gateway has built-in USB support, allowing to use its micro-USB to flash and debug your applications without any external devices.  It is possible also to power the Ethernet IoT Gateway over this micro USB port.

![](http://i.imgur.com/nkCFuuK.jpg)


### Flashing a 6lbr image to the Zolertia Ethernet IoT Gateway

Clone 6lbr repository if you don't have it already

````
git clone --recursive https://github.com/cetic/6lbr.git
cd 6lbr
git submodule update --init
git checkout develop
````

Compile 6lbr images.

````
cd examples/6lbr
make tools
make TARGET=zoul all
````

Depending on the [Operation Mode](https://github.com/cetic/6lbr/wiki/6LBR-Modes), you might want to flash any of the following images to the Zolertia Ethernet Gateway:

````
6lbr/examples/6lbr$ ls bin_zoul/

cetic_6lbr_6lr.bin                      cetic_6lbr_router.bin
cetic_6lbr_full_transparent_bridge.bin  cetic_6lbr_rpl_relay.bin
cetic_6lbr_ndp_router.bin               cetic_6lbr_smart_bridge.bin

````

To program a device using any of this image (in this example we are going to use the Smart Bridge):

````
6lbr/examples/6lbr$ python ../../tools/cc2538-bsl/cc2538-bsl.py -e -w -v bin_zoul/cetic_6lbr_smart_bridge.bin
````

This will show the following output:

````
6lbr/examples/6lbr$ python ../../tools/cc2538-bsl/cc2538-bsl.py -e -w -v bin_zoul/cetic_6lbr_smart_bridge.bin
Opening port /dev/ttyUSB0, baud 500000
Reading data from bin_zoul/cetic_6lbr_smart_bridge.bin
Connecting to target...
    Target id 0xb964, CC2538
Erasing 524288 bytes starting at address 0x200000
    Erase done
Writing 524288 bytes starting at address 0x200000
    Write done                                
Verifying by comparing CRC32 calculations.
    Verified (match: 0x2b0b7ac9)
````

### Using a RE-Mote or Firefly as Ethernet Gateway

To this date the Ethernet IoT Gateway is under production and available in pre-sale.  In the meantime if you want to jump into 6lbr you have the following options:

* Use an external [ENC28J60 module](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/)
* Use a [RE-Mote](http://zolertia.io/product/hardware/re-mote) or a [Firefly](http://zolertia.io/product/hardware/firefly).

#### Assembly an Ethernet Gateway using a Firefly and ENC28J60

To-Do

![](http://i.imgur.com/mU5IgD7.jpg)

#### Assembly an Ethernet Gateway using a RE-Mote

The recommended pin-out is different than the one in the `examples/6lbr/platforms/zoul/6lbr-conf-zoul.h`, change the following pin definitions as follow:

````
#define CC2538_ENC28J60_CONF_CLK_PORT   GPIO_C_BASE
#define CC2538_ENC28J60_CONF_CLK_PIN    2

#define CC2538_ENC28J60_CONF_MOSI_PORT  GPIO_C_BASE
#define CC2538_ENC28J60_CONF_MOSI_PIN   3

#define CC2538_ENC28J60_CONF_MISO_PORT  GPIO_A_BASE
#define CC2538_ENC28J60_CONF_MISO_PIN   5

#define CC2538_ENC28J60_CONF_CS_PORT    GPIO_D_BASE
#define CC2538_ENC28J60_CONF_CS_PIN     1
````

And connect the ENC28J60 as follow:

![](https://github.com/contiki-os/contiki/raw/master/platform/zoul/images/remote-pinout-front.png)

![](http://i.imgur.com/7PMzh6t.png)

![](http://i.imgur.com/JU8ADzQ.jpg)