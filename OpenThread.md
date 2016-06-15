# OpenThread

![](https://github.com/openthread/openthread/raw/master/doc/images/openthread_logo.png)

> [OpenThread](https://github.com/openthread/openthread) is an open-source implementation of the [Thread](http://threadgroup.org/technology/ourtechnology) networking protocol. With OpenThread, Nest is making the technology used in Nest products more broadly available to accelerate the development of products for the connected home.

> The Thread specification defines an IPv6-based reliable, secure and low-power wireless device-to-device communication protocol for home applications. More information about Thread can be found on threadgroup.org.

## Install

The [Pull Request](https://github.com/openthread/openthread/pull/148) added support for the CC2538 system-on-chip, the same used in the [[RE-Mote]].  The following instructions assume you are using Linux and alike, in a nutshell we will first clone the OpenThread repository, the toolchain to compile the examples and the necessary scripts to flash the Zolertia RE-Motes.

````
sudo apt-get update
sudo apt-get install gcc-arm-none-eabi gdb-arm-none-eabi
sudo apt-get install python-pip
pip install intelhex
pip install python-magic
````

Get the code and configure:

````
cd $HOME
git clone --recursive https://github.com/openthread/openthread
git clone --recursive https://github.com/JelmerT/cc2538-bsl
cd openthread
./bootstrap
````

## Compile and program a RE-Mote

To compile the `RE-Mote (CC2538)` example:

````
make -f examples/cc2538/Makefile-cc2538
arm-none-eabi-objcopy -O binary output/bin/arm-none-eabi-soc output/bin/arm-none-eabi-soc.bin
````

To flash the binary to the `RE-Mote`:

Connect the `RE-Mote` over a micro-USB cable as shown below.

![](http://i.imgur.com/M1Iz3Kd.jpg)

There's no need to manually unlock the bootloader, the on-board PIC on the `RE-Mote` will automatically handle this.

And run the following command:

````
python $HOME/cc2538-bsl/cc2538-bsl.py -e -w -v -p /dev/ttyUSB0 -a 0x00200000 output/bin/arm-none-eabi-soc.bin
````

Note the `/dev/ttyUSB0` is the USB port to which the `RE-Mote` is connected, to find out you can run this command:

````
dmesg | grep ttyUSB
[ 1390.565238] usb 3-2: *cp210x converter now attached to ttyUSB0*
````

## Running the `CLI` and your first OpenThread application

The OpenThread CLI exposes configuration and management APIs via a command line interface.  This CLI may be used to play with OpenThread and may be used along side additional application code.  The OpenThread test scripts use this CLI to execute test cases.

A comprehensive list of the available commands in available at:

https://github.com/openthread/openthread/blob/master/src/cli/README.md

### Configure the network and devices

For this example you will need at least two Zolertia `RE-Motes`.  Flash both devices as shown above and connect over USB.

You can use any serial console program like [Putty](https://apps.ubuntu.com/cat/applications/oneiric/putty/) or [Minicom](https://help.ubuntu.com/community/Minicom), using `115200 8/N/1` as configuration.

To test the `CLI` first retrieve the current channel

````
channel
````

This should return something like:

````
> channel
11
Done
````

Change the `channel` to `26` as follows:

````
channel 26
````

Read back the `channel` parameter to check it has been set.

Repeat the above for the second `RE-Mote` and read also the following address parameters to be used later:

````
> extaddr
fd7fdbf2624f1f25
Done

> panid 1234
Done

> extpanid
dead00beef00cafe
Done

> ipaddr
fdde:ad00:beef:0:0:ff:fe00:0
fe80:0:0:0:0:ff:fe00:0
fdde:ad00:beef:0:3b99:9bab:4d1f:ac08
fe80:0:0:0:ff7f:dbf2:624f:1f25
Done

> networkname
OpenThread
Done
````

### Configure the leader Node

We are assuming we have two Zolertia `RE-Motes`, one connected in `/dev/ttyUSB0` and the other in `/dev/ttyUSB1`.  Let us start `OpenThread` by running the `start` command, wait a few seconds and check if we are the network leader using the `state` command.

````
> start
start
Done
> state
state
leader
Done
````

Now start the second node (the one connected in `/dev/ttyUSB1` in our example):

````
> start
start
Done
````

Scanning for available networks using the `scan` command should yield:

````
> scan
| J | Network Name     | Extended PAN     | PAN  | MAC Address      | Ch | dBm | LQI |
+---+------------------+------------------+------+------------------+----+-----+-----+
| 0 | OpenThread       | dead00beef00cafe | 04d2 | fd7fdbf2624f1f25 |  0 | -90 | 107 |
Done
````

Ping the device using the `ping` command

````
ping fdde:ad00:beef:0:3b99:9bab:4d1f:ac08
16 bytes from fdde:ad00:beef:0:3b99:9bab:4d1f:ac08: icmp_seq=0 hlim=64
````
