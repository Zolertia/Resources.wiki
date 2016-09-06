# Measure the current consumption of the CC2538

The `RE-Mote` allows to measure the current consumption of the `CC2538` using a standard jumper or wires, the only requirement is to remove the `R7` resistor, and solder either a jumper (1206 size) or wires.  We `R7` resistor size was chosen to ease de-soldering and soldering back if required.

[![](http://i.imgur.com/c3KSdtT.jpg)](http://i.imgur.com/c3KSdtT.jpg)

This is directly connected to the CC2538's `D+SOC` pin, the SoC power supply.

This feature is available in both `RE-Motes revision A` and `RE-Motes revision B`.