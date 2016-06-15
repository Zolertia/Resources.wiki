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

Read back the `channel` parameter to check it has been set.  Next set the followings:

````

````