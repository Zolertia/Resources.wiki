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
make TARGET=zoul all
````

Depending on the [Operation Mode](https://github.com/cetic/6lbr/wiki/6LBR-Modes), you might want to flash any of the following images to the Zolertia Ethernet Gateway:

````
6lbr/examples/6lbr$ ls bin_zoul/

cetic_6lbr_6lr.bin                      cetic_6lbr_router.bin
cetic_6lbr_full_transparent_bridge.bin  cetic_6lbr_rpl_relay.bin
cetic_6lbr_ndp_router.bin               cetic_6lbr_smart_bridge.bin

````

### Assembly an Ethernet Gateway using a Firefly and ENC28J60

![](http://i.imgur.com/mU5IgD7.jpg)

### Assembly an Ethernet Gateway using a RE-Mote

![](http://i.imgur.com/JU8ADzQ.jpg)