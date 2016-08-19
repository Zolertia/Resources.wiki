
These are the most important enhancements from Revision A:

* Replaced PIC Low Power PIC12F635 for PIC16F1509.
* PIC low power now can be powered over battery or USB, solving the errata in battery management.
* nanoTimer (TPL5110DDCT) was removed and now shutdown temporizations can be managed using the RTCC and PIC low power.
* Replaced LED RGB for a cheaper one (ASMB-MTB0-0A3A2).
* RTCC Interrupt 1 is now connected to PD3 pin from CC2538.
* Added battery monitoring in PIC Low Power.
* Improved noise prevention in USB transmission lines.
* Changed 3.3V Ziglet Interrupt/Generic pin to PD0 from CC2538.
* Provide TDI and TDO pins for LED's connection.
* ADC 5V input is now capable for current and voltage sensors.
* Changed CC1200 LDO to provide a 3.3V supply instead of 3V.
* Fixed silkscreen pinout assignations.
* Added 1 position on each external connector.
* Deleted JTAG pins not configured as GPIO (TMS, TCK) from external connector.
* Pitch between external connectors are now 2.54mm multiple, compatible for protoboard connections.
* Modified Battery pinout orientation for easier connection with housing.
* Improved labeling on PCB for correct indication to user (USB and switch indicators, ...).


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
