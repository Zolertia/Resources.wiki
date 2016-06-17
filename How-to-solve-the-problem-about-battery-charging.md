For a correct functionallity of the battery charger is necessary to do a hardware modification which can have repercussions about the ultra low power consumption mode of the system, although it will continue allowing other low power consumption features that can be used for low power applications.

To do this modification by your own will only be necessary to remove R26, desoldering the component and soldering it to R28. Placing this 0 ohm resistor to R28 will allow the battery charger be in normal operation mode. 

See the images below to know where are the components in the board and the corresponding design:

___Designators of the resistors to modify___

![Component designators](https://cloud.githubusercontent.com/assets/10849915/16151041/06e6e354-349b-11e6-9b4b-7320c23b0e1e.png)


___Previous placement___

![Previous placement](https://cloud.githubusercontent.com/assets/10849915/16151460/6abb8194-349d-11e6-8d1d-4aebdf821027.png)

___New placement___

![New placement](https://cloud.githubusercontent.com/assets/10849915/16151464/6e294f8c-349d-11e6-965d-1147a38e8791.png)



This errata will be solved in next hardware revisions (Rev. B).
