## What do I get with this?
This application is used to have a look of all the information about packets sent between devices.

In this case is used for IEEE 802.15.4 2.4GHz band
 
## What do I need?
To build the application you will need:

 * [Zolertia Firefly](https://github.com/Zolertia/Resources/wiki/Firefly)
 * At least one IEEE.802.15.4 2.4GHz device

Install [Wireshark](https://www.wireshark.org/).

Install the [Zolertia toolchains](https://github.com/Zolertia/Resources/wiki/Toolchain-and-tools) and tools if you don't have it.

Create a folders for contiki e.g. on Desktop````/Desktop$ mkdir contikiOS```` 

Now clone the [contikiOS](https://github.com/contiki-os/contiki) repository, update using````/contikiOS$ git submodule update --init````

Once downloaded, go to the directory: ````/contiki/examples/sensniff$````

Edit the [project-conf.h](https://github.com/contiki-os/contiki/blob/master/examples/sensniff/project-conf.h), adding this lines. Remember to change the PANID and the channel to the ones you have configured previously.
````
#undef IEEE802154_CONF_PANID
#define IEEE802154_CONF_PANID      0xABCD

/* The following are Zoul (RE-Mote, etc) specific */
#undef CC2538_RF_CONF_CHANNEL
#define CC2538_RF_CONF_CHANNEL     26
````

Now we burn the program on Firefly ````/contiki/examples/sensniff$ make TARGET=zoul BOARD=firefly sensniff.upload````

After this, we need to open the Python script that convert the Firefly serial to a wireshark format: ````/contiki/tools/sensniff$````

We execute the python and the terminal will be similar to:
````
/contiki/tools/sensniff$ python sensniff.py -d /dev/ttyUSB0
Commands:
c: Print current RF Channel
m: Print Min RF Channel
M: Print Max RF Channel
n: Trigger new pcap header before the next frame
h,?: Print this message
<number>: Change RF channel.
q: Quit
Sniffing in channel: 26
````

Execute Wireshark: ````sudo wireshark -i /tmp/sensniff```` and inicialialice  /tmp/sensniff 

[![](http://i.imgur.com/bI3jjYD.jpg?1)](http://i.imgur.com/bI3jjYD.jpg?1)

Configure the protocol IEEE 802.15.4 

[![](http://i.imgur.com/mOtX7PR.jpg)](http://i.imgur.com/mOtX7PR.jpg)

If any device transmit over radio with parameter configured previously Firefly will captured it and transferred to Wireshark like this.

[![](http://i.imgur.com/O9uU253.jpg)](http://i.imgur.com/O9uU253.jpg)
