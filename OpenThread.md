# OpenThread

## Install

New [Pull Request](https://github.com/openthread/openthread/pull/148) adding support for the CC2538 system-on-chip, the same used in the [[RE-Mote]]:

````
cd $HOME
git clone --recursive https://github.com/openthread/openthread
git clone --recursive https://github.com/JelmerT/cc2538-bsl
cd openthread
git remote add jwhui https://github.com/jwhui/openthread
git fetch jwhui && git checkout pr/cc2538-example
./bootstrap
````

## Compile and program a RE-Mote

To compile the `RE-Mote (CC2538)` example:

````
make -f examples/cc2538/Makefile-cc2538
arm-none-eabi-objcopy -O binary output/bin/arm-none-eabi-soc output/bin/arm-none-eabi-soc.bin
````

To flash the binary to the `RE-Mote`:

````
python $HOME/cc2538-bsl/cc2538-bsl.py -e -w -v -a 0x00200000 output/bin/arm-none-eabi-soc.bin
````

## Running the `CLI` and your first OpenThread application

The OpenThread CLI exposes configuration and management APIs via a command line interface.  This CLI may be used to play with OpenThread and may be used along side additional application code.  The OpenThread test scripts use this CLI to execute test cases.

A comprehensive list of the available commands in available at:

https://github.com/openthread/openthread/blob/master/src/cli/README.md

### Configure the network and devices

To test the `CLI` first retrieve the current channel

````
channel
````

This should return something like (echo is enabled):

````
channel
11
Done
````

Change the `channel` to `26` as follows:

````
channel 26
````

Read back the `channel` parameter to check it has been set.  Read also the following address parameters to be used later:

````
extaddr
fd7fdbf2624f1f25
Done

extpanid
dead00beef00cafe
Done

ipaddr
fdde:ad00:beef:0:0:ff:fe00:0
fe80:0:0:0:0:ff:fe00:0
fdde:ad00:beef:0:3b99:9bab:4d1f:ac08
fe80:0:0:0:ff7f:dbf2:624f:1f25
Done

networkname
OpenThread
Done
````