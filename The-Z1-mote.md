# Zolertia Z1 mote

The **Z1 platform** is a general purpose development platform for wireless sensor networks (WSN) designed for researchers, developers, enthusiasts and hobbyists. It is a platform compatible with the successful Tmote™ family motes with several enhancements that offers roughly a 2x performance in several aspects.

![Zolertia Z1 platform](http://i.imgur.com/TTwzzeG.png)

## Features

Ultra-Low Power MCU and 2.4GHz Transceiver

Z1 is equipped with a second generation MSP430F2617 low power microcontroller, which features a powerful 16-bit RISC CPU @16MHz clock speed, built-in clock factory calibration, 8KB RAM and a 92KB Flash memory. Also includes the well known CC2420 transceiver, IEEE 802.15.4 compliant, which operates at 2.4GHz with an effective data rate of 250Kbps. Z1 hardware selection guarantees the maximum efficience and robustness with low energy cost.
2 x Digital Built-in sensors

Z1 comes with built-in digital sensors ready to work: a digital programmable accelerometer (ADXL345) and a digital temperature sensor (TMP102) are on the main board.
Up to 4 External Sensors

Z1 is compatible with Phidgets and many other analog and digital sensors. Stay tuned for an upcoming release of the new sensor interface developed in Zolertia Labs: Ziglets. Enhancing the way the world can be seen, in just one device.
USB Programming Ready

Z1 do not require any external hardware to be programmed, built-in full USB capability allows quick developing of WSN applications and rapid integration with multiple systems.
Flexible Powering

The board can be powered in many ways: Battery Pack (2xAA or 2xAAA), Coin Cell (up to 3.6V), USB Powered, Directly Connected through two wires comming from a power source. USB VCC and GND pins are available on the digital buses expansion port. You can connect to this pins any power of source from 4V to 5.25V and it will be regulated to 5V and 3V.

## Supported Operative systems

The **Z1 mote** has been extensively ported to several operating systems:

* [Contiki OS](https://github.com/contiki-os/contiki/tree/master/platform/z1)
* [RIOT OS](https://github.com/RIOT-OS/RIOT/tree/master/boards/z1)
* [OpenWSN](https://github.com/openwsn-berkeley/openwsn-fw/tree/develop/bsp/boards/z1)
* [TinyOS](https://github.com/tinyos/tinyos-main/tree/master/tos/platforms/z1)
* [MansOS](http://mansos.edi.lv/)