# RE-Mote Rev.B Power Management

 RE-Mote in revision B has a different functionality than older versions. This section describes the functionality, commands and procedure specs of the power management on rev.B. The main goal was place a power supply microcontroller to manage multiple options from battery charger and add additional control enhacements. The duty cycle when system is off has controlled better, and we can get more information of that.

With all, we can added these basic characteristics:
   - PIC16F1509 as main power supply microcontroller.
   - I2C communication commands.
   - Low power that turns off the system (by command).
   - Get information about what still doing the battery charger.   
   - 200 bytes of additional user data.
   - Interface more easely than last versions.

![]([Basic Schem of Power Management on RE-Mote](http://i.imgur.com/HRW29yB.png))

## Communication with power management
To communicate with power management module is through I2C. The address is 0x7F (support 100 kpbs at maximum). Drivers of power suplpy is uploaded in repo.

The next section analyses the commands one by one, explaining all options of that.

## Registers
Next commands will be avaliable on contiki drivers

| Name  | Register Number | Bits num | Read/Write |
| :------- | :---------: | :-------: | :--------: |
| - [**Power Enable**](#power-enable)  | 0x22 |  8 bits | R/W |
| - [**Current Charge Limit**](#current-charge-limit) |  0x23 | 8 bits | R/W |
| - [**Charge Enable**](#charge-enable) | 0x24 | 8 bits | R/W |
| - [**System Enable Input**](#system-enable-input) | 0x25 | 8 bits | R/W |
| - [**Config External Reference**](#config-external-reference) | 0x26 | 8 bits | R/W |
| - [**Hard Sleep Configuration**](#hard-sleep-configuration) | 0x27 | 8 bits | R/W |
| - [**Soft Sleep Configuration**](#soft-sleep-configuration) | 0x28 | 8 bits | R/W |
| - [**Secure Soft Time**](#secure-soft-time) | 0x29 | 32 bits | R/W |
| - [**Get Voltage**](#get-voltage) | 0x2A | 16 Bits | R |
| - [**Get Firmware Version**](#get-firmware-version) | 0x2B | 8 Bits | R/W |
| - [**Get Number Cycles**](#get-number-cycles) | 0x2C | 32 Bits | R/W* |
| - [**Data Custom Bytes**](#data-custom-bytes) | [0x32:0xFA]* | 8 Bits | R/W |

***
### Power Enable
Register bits (address 0x22):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Enable bit |

  This command cuts the general battery voltage to all system. Enabling this writting a "1" in this register means that these parts will not been powered:
  - CC2538
  - CC1200
  - Power charger
  - SD

***

### Current Charge Limit
Register bits (address 0x23):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Major bit  | Minor bit |
In this register, only the two LSB bits is allowed.
This register describes the current limit to charge the battery.

| Value | Description |
------- | :----------:
0    | 100mA
1    | 500mA
2    | By External Resistor
3    | Stand By current

***
### Charge Enable
Register bits (address 0x24):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Enable bit |
  One special option on power management is to stop the option to charge the battery. When this register is enabled, automatically stops the charge mode. This can be useful to get more control in battery charge, and it can be disabled if no battery is present on system.

***
### System Enable Input
Register bits (address 0x25):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Enable bit |
Write 1 to connect the battery to the system output. Charging is also disabled.

***
### Config External Reference
Register bits (address 0x26):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Enable bit |

This register is related with the acquisition of battery voltage. Writting "1" means that the acquisition will be from external circuitery placed around power supply controller. Writting "0" is a microcontroller internal acquisition. There have no differences in fact, << make tests on two options >>.

***
### Hard Sleep Configuration
Register bits (address 0x27):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Enable bit |


Hard sleep is used with RTC. Enabling this method, the PM will wait until an event of RTC is made. 
* it can be used with SOFT_TIME register if we want to get a security methor to start-up if the RTCC fails. But, it consumes more power (Because the microcontroller will be checking this continually).
* it needs a shutdown_now command

***
### Soft Sleep Configuration
Register bits (address 0x28):

| 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A|N/A| Enable bit |

Writing "1" in this, cause a shut down in all system. This needs a previous "Secure Soft Time". 

***
### Secure Soft Time
Register bits (address 0x29):

This register is the time Out expiration for Hard or Soft sleep. Any value highter than 0 placed here will count at sleep process. This is a 32-bit register.

***
### Get Voltage
Register bits (address 0x2a):

When we read this register, we will obtain the current voltage of the battery. The battery voltage is obtained by the same read command, and it could need a little time. The format of output is a uint16_t /100. Example:
338  --> 3,38 Volts

***
### Get Firmware Version
Register bits (address 0x2b):
Get the firmware version. If is 15, we need to divide by 10 (1.5).

***
### Get Number Cycles
Register bits (address 0x2c)
Number cycles have been placed as the number of sleeps taken. This could be useful if we use the external RTC (as hard sleep mode) and we will not fix the same date at init. Then, any star-up after 0 will not write the initial date config.
Writing any value in this register cause to reset to 0.

***
### Data Custom Bytes
Register bits:
Starting accessible address: 0x32
Final accessible address: 0xFA

This 200 bytes space have been left free by user custom actions. User can save and load data temporally (is not flash) until the device will not powered.  

***

Fill examples:



Add test code:


Add image and capture of the cycles:

Add power supply data:


// To add an image: 
[![](http://i.imgur.com/2do49a4.png (58KB) )](http://i.imgur.com/2do49a4.png (58KB) )

