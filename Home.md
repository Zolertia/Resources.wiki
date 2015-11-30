# Zolertia Online Resources and documentation

Hello! welcome to Zolertia!

This resource page will show you how to setup and use the Zolertia platforms to connect your sensors, actuators and devices to Internet.

Too long to read? feel free to take a shortcut!

* Quickstart guide

* Just show me a quick example, I'm at a hackathon!

If you made it to this point, let's get started!

## Zolertia platforms

### The Z1 mote

The Z1 mote was Zolertia's first commercially available platform, it has been around for more than 5 years and it has been widely used in more than 23 countries, featured in more than 40 scientific publications, and it has been part of the academic and research community since its launch.  The Z1 has a MSP430 16-bit MCU (16 MHz, 8 Kb RAM and 92 Kb flash), a 2.4 GHz radio interface compatible with the IEEE 802.15.4 standard, 2 on-board digital sensors (temperature and 3-axis accelerometer) and an external flash memory.

### The Zoul module

The Zoul module is the new heart and soul of the new line of Zolertia platforms, it comprises a powerful 32-bit ARM Cortex-M3 (32 MHz, 32 Kb RAM and 512 Kb flash) System on Chip (SoC), with hardware security acceleration, USB 2.0 and dual band support: a built-in 2.4 GHz and 863-950 MHz radio interfaces compatible with the IEEE 802.15.4 standard (the radios are also PHY/MAC compatible with Thread and SIGFOX).  The following platforms have a zoul inside:

#### [Zolertia RE-Mote Platform](https://github.com/Zolertia/Resources/wiki/RE-Mote)

The RE-Mote is a hardware development platform designed jointly with universities and industrial partners, in the frame of the European research project RERUM (REliable, Resilient and secUre IoT for sMart city applications).  The RE-Mote aims to fill the gap of existing IoT platforms lacking an industrial-grade design and ultra-low power consumption, yet allowing makers and researchers alike to develop IoT applications and connected products.

#### Firefly breakout board

The Firefly is a breakout board designed to inspire.  It exposes the most basic Zoul features, sporting only the most down-to-core features to work with the Zoul

## Supported Operative Systems

As embedded devices are meant to run on constrained resources, normally it can run applications as [bare metal](https://en.wikipedia.org/wiki/Bare_machine), or running an Operative System specifically designed for embedded systems.

Zolertia platforms have been ported to the following Open Source Operative Systems:

* **Contiki OS** is an open source operating system for networked, memory-constrained systems with a particular focus on low-power wireless Internet of Things devices.  It supports a full IP network stack IPv4 and IPv6), with standard IP protocols such as UDP, TCP, and HTTP, in addition to the new low-power standards like 6lowpan, RPL, and CoAP.

* **RIOT** is an operating system designed for a low memory footprint, high energy efficiency, real-time capabilities, a modular and configurable communication stack, and support for a wide range of low-power devices. RIOT provides a microkernel, utilities like cryptographic libraries, data structures (bloom filters, hash tables, priority queues), or a shell, different network stacks.

Alternatively you can use the stacks and source code available from Texas Instruments to build your own application, it has an extensive support for wireless communication and driver libraries.

## Tools and Resources

## Online documentation

This section contains the latest available information of Zolertia platforms, including datasheet, design files (gerbers, layer information, etc.), pin-out, as well as useful information and publications about the devices.

### Datasheets

* Zolertia Z1 mote
* RE-Mote platform

### Pin-Out

* Zolertia Z1 mote
* [RE-Mote platform](https://github.com/Zolertia/Resources/wiki/RE-Mote#re-mote-pin-out)

### Design files

* Zolertia Z1 mote
* RE-Mote platform

### Others

* Publications
* Link to guides and sites