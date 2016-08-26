
These are the most important enhancements from Revision A:

* Replaced "Low Power PIC" PIC12F635 for PIC16F1509
* Simplified "shutdown mode" operation, now commands are sent over I2C to the "Low Power PIC"
* PIC low power now can be powered over battery or USB, solving the errata in battery management.
* NanoTimer (TPL5110DDCT) was removed and now shutdown temporizations can be managed using the RTCC and PIC low power.
* Replaced LED RGB (ASMB-MTB0-0A3A2).
* RTCC Interrupt 1 is now connected to PD3 pin from CC2538.
* Added battery monitoring via the "Low Power PIC", readable over I2C command.
* Improved noise prevention in USB transmission lines.
* Changed 3.3V Ziglet Interrupt/Generic pin to PD0 from CC2538.
* Mapped TDI and TDO pins to LED's.
* ADC 5V input is now capable for current and voltage sensors.
* Changed CC1200 LDO to provide a 3.3V supply instead of 3V.
* Fixed silkscreen pinout assignations.
* Added 1 position on each external connector.
* JTAG pins (TMS, TCK) are not exposed on lateral connectors, just only through the JTAG connector.
* Pitch between external connectors are now 2.54 mm multiple, compatible with most protoboards.
* Modified Battery pinout orientation for easier connection with housing.
* Improved labelling on PCB for correct indication to user (USB and switch indicators, ...).


Main features improved:

| features |RE-Mote Rev.A| RE-Mote Rev.B |
| ------ | -------- | ------- |
| PIC Low Power | PIC12F635 | PIC16F1509 |
| PIC Low Power Supply | Battery | Battery or USB |
| nanoTimer | Yes | No |
| Led RGB | CLV1A-FKB-CJ1M1F1BB7R4S3 | ASMB-MTB0-0A3A2 |
| RTCC Interrupt 1 | PA3 (CC2538 pin) | PD3 (CC2538 pin)|
| Battery monitor | No | Measured by PIC Low Power|
| RTCC Interrupt 1 | PA3 (CC2538 pin) | PD3 (CC2538 pin)|
| 
