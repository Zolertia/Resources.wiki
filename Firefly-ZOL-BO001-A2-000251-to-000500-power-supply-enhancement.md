First batch of Fireflys Rev-A2 has a supply issue but can be solved on next production change a component.

This issue is visible when you connect a external devices (sensors, actuators...) the selected component can not supplied enough current.

If you supply the Firefly over battery holder this issue not affects.

### Resolutions:
* Debug the application with external 2xAA battery connected on VBAT pin.
* Change diode placed on Q4 component for this P/N:[DB2S20500L](http://www.digikey.es/product-detail/es/panasonic-electronic-components/DB2S20500L/DB2S20500LCT-ND/2326091) [![](http://i.imgur.com/OzgZAq9.jpg?3)](http://i.imgur.com/OzgZAq9.jpg?3)

### Datasheet

The datasheet is available for download [Here](https://github.com/Zolertia/Resources/raw/master/Firefly/Hardware/Revision%20A/Datasheets/ZOL-BO001-A%20-%20Firefly%20revision%20A%20Datasheet%20v.1.0.0.pdf)