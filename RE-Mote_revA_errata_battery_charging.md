# RE-Mote revision A errata: How to solve the problem about battery charging

For a correct functionality of the battery charger is necessary to do a hardware modification which can have repercussions about the ultra low power consumption mode of the system, although it will continue allowing other low power consumption features that can be used for low power applications.

To do this modification by your own will only be necessary to remove `R26`, de-soldering the component and soldering it to `R28`. Placing this 0 ohm resistor to `R28` will allow the battery charger be in normal operation mode. 

See the images below to know where are the components in the board and the corresponding design:

## Designations of the resistors to modify

![Component designators](https://cloud.githubusercontent.com/assets/10849915/16151041/06e6e354-349b-11e6-9b4b-7320c23b0e1e.png)

## Previous placement

![Previous placement](https://cloud.githubusercontent.com/assets/10849915/16151460/6abb8194-349d-11e6-8d1d-4aebdf821027.png)

## New placement

![New placement](https://cloud.githubusercontent.com/assets/10849915/16151464/6e294f8c-349d-11e6-965d-1147a38e8791.png)

This bug is fixed in next hardware revision (Rev. B).
