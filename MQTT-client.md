# Zolertia MQTT client

The MQTT client allows to connect different cloud platforms and sensors into real-world applications.

## What is MQTT?

MQTT (formerly MQ Telemetry Transport) is a publish-subscribe based messaging protocol on top of the TCP/IP protocol. It is designed for connections with remote locations where a _small code footprint_ is required or where the network bandwidth is limited.

The publish-subscribe messaging pattern requires a message broker. The broker is responsible for distributing messages to interested clients based on the topic of a message.

MQTT has defined three levels of Quality of Service (QoS):

* QoS 0: The broker/client will deliver the message once, with no confirmation (fire and forget)
* QoS 1: The broker/client will deliver the message at least once, with confirmation required.
* QoS 3: The broker/client will deliver the message exactly once by using a four-step handshake.

Other features of MQTT are:

* Keep-Alive message (PINGREQ, PINGRESP).
* A broker can detect client disconnection, even without an explicit DISCONNECT message.
* _Last Will and Testament_ message: specified in CONNECT message with topic, QoS and retain. On unexpected client disconnection, the “Last Will and Testament” message is sent to subscribed clients.
* _Retain_ message: a PUBLISH message on a topic is kept on the broker which allows a new connected subscriber on the same topic to receive this message (last known good message).
* _Durable_ subscription: on client disconnection, all subscriptions are kept on the broker and recovered on client reconnection.

MQTT reserves TCP/IP port 1883 and 8883, the later for using MQTT over SSL.

## Zolertia MQTT client

The MQTT client features the required functions to connect, subscribe and publish data to a MQTT broker, easily allowing cloud-specific applications and sensors/actuators to be implemented on top, fastening the implementation of real-world applications.  

The MQTT application uses [Cetic 6lbr](http://cetic.github.io/6lbr/) as the Border Router, handling the configuration and traffic of the IPv4/IPv6 annd 6LoWPAN networks.

The MQTT client features:

* Supports IPv4 and IPv6 cloud platforms
* DHCP enabled as default
* Support out-of-the-box for the following cloud platforms: [IBM Bluemix](https://quickstart.internetofthings.ibmcloud.com/#/), [The Things.io](https://thethings.io/), [Relayr.io](https://relayr.io/)
* Provisioning over browser (configuring user and password over Chrome, Firefox, ...)
* Save provisioning information to flash memory
* Implements structure to validate and publish sensor data to a Broker, allowing seamless configuration of sensor parameters (minimum and maximum allowed values, resolution)
* Implements structure to check for values over/below given thresholds to publish alarms to a Broker
* Implements structure to receive commands handlers, to implement custom commands at the application level
* Basic set of status information included in publications: Device ID, RSSI (strenght signal indicator), parent address
* Basic set of commands included as default: toggle LED, reboot, enable and disable sensors, change periodic publish interval
* Integrates several sensors and actuators, independently from the chosen Cloud platform

### Implemented use cases

The following are just the first use cases implemented, providing real-world applications and business logic:

#### RE-Mote demonstrator

Exposes the hardware functionalities and allows to quick-dive into your very own RE-Mote platform.

* Publish periodically the device ID, parent address, RSSI
* Publish periodically the internal core temperature and battery level
* Publish periodically the on-board ADC (analogue to digital converter) values (ADC1 and ADC3 ports), you can connect any sensor and see its value.
* Remotely toggle the LEDs using commands
* Remotely change the periodic publish interval

#### Cold chain monitoring

Remotely monitor the temperature and humidity of refrigerated units used to store and transport sensitive material, like medicines, organs and food supplies.

* Publish periodically the device ID, parent address, RSSI
* Publish periodically the temperature and humidity values
* Publish periodically the configured temperature and humidity threshold, used to check for values over the configured threshold and send an alarm (a publication to a separate alarm topic).
* Remotely toggle the LEDs using commands
* Remotely change the periodic publish interval
* Enable and disable the sensors remotely

This application requires the [Temperature and Humidity sensor: SHT21/SHT25](http://zolertia.io/product/sensors/temp-humidity-sensor-sht21) sensor.

#### Basic agriculture weather monitoring

Monitor the weather conditions of your crops, greenhouses and gardens remotely.  Smartening your agriculture process will optimize for the best quality of agricultural products.  Use with the Irrigation use case to also control the soil moisture level of your crops.

* Publish periodically the device ID, parent address, RSSI
* Publish periodically the temperature, humidity, ambient light and atmospheric pressure values
* Publish periodically the configured temperature, humidity, light and atmospheric pressure thresholds, used to check for values over the configured threshold and send an alarm (a publication to a separate alarm topic)
* Remotely toggle the LEDs using commands
* Remotely change the periodic publish interval
* Enable and disable the sensors remotely

This application requires the following sensors:

* [Temperature and Humidity sensor: SHT21/SHT25](http://zolertia.io/product/sensors/temp-humidity-sensor-sht21)
* [Ambient light sensor: TSL2563](http://zolertia.io/product/sensors/tsl-light-sensor-0)
* [Atmospheric pressure sensor: BMP180](http://zolertia.io/product/barometer-sensor)

#### Irrigation control

The Irrigation application allows to control and monitor the moisture of your soil and remotely watering your plants.  Use together with the Basic Agriculture application for further results.

* Publish periodically the device ID, parent address, RSSI
* Publish periodically the soil moisture level
* Publish periodically the configured soil moisture threshold, used to check for values over the configured threshold and send an alarm (a publication to a separate alarm topic)
* Remotely activate an electrovalve and water your plans
* Remotely toggle the LEDs using commands
* Remotely change the periodic publish interval
* Enable and disable the sensors remotely

This application requires the following:

* [Sparkfun Soil Moisture sensor](https://www.sparkfun.com/products/13322)
* [Sparkfun solenoid valve](https://www.sparkfun.com/products/10456)

### What do I need?


### How does it works?

The MQTT client just requires to things: a MQTT broker or cloud platform to publish and subscribe to, and sensors/actuators, that's it.  The magic happens in the `Makefile`:

````
# Platform options: relayr, thingsio, bluemix
MQTT_PLATFORM ?= bluemix

# Sensor options: fridge, agriculture, remote, irrigation
MQTT_SENSORS  ?= remote
````

Or over the command line:

`make mqtt-client MQTT_PLATFORM=bluemix MQTT_SENSORS_remote`


````
Contiki-develop-20160421-4-gde85971
Zolertia eth-gw
Rime configured with address 00:12:4b:00:06:16:0f:42
 Net: sicslowpan
 MAC: CSMA
 RDC: nullrdc
NOTICE: 6LBR: Starting 6LBR version 1.4.x (Contiki-develop-20160421-4-gde85971)
INFO: NVM: Reading 6LBR NVM
INFO: NVM: NVM Magic : 2009
INFO: NVM: NVM Version : 5
NOTICE: 6LBR: Log level: 30 (services: ffffffff)
INFO: ETH: ENC28J60 init
INFO: ETH: Eth MAC address : 06:00:06:16:0f:42
INFO: ENC: resetting chip
INFO: ETH: ENC-28J60 Process started
INFO: LLSEC: Using 'nullsec' llsec driver
INFO: 6LBR: Security layer initialized
INFO: 6LBR: Tentative local IPv6 address fe80::212:4b00:616:f42
INFO: 6LBR: Tentative global IPv6 address (WSN) aaaa::212:4b00:616:f42
INFO: 6LBR: Tentative global IPv6 address (ETH) bbbb::100
INFO: 6LBR: RA Daemon enabled
INFO: 6LBR: Checking addresses duplication
INFO: NVM: Flashing 6LBR NVM
ERROR: NVM: verify NVM failed, retry
INFO: NVM: Flashing 6LBR NVM
INFO: 6LBR: Configured as DODAG Root aaaa::212:4b00:616:f42
INFO: 6LBR: Starting IP64
Starting DHCPv4
INFO: 6LBR: Starting as RPL ROUTER
INFO: NODECFG: Node Config init
INFO: HTTP: Starting webserver on port 80
INFO: UDPS: UDP server started
INFO: DNS: DNS proxy started
INFO: 6LBR: CETIC 6LBR Started
INFO: 6LBR: Set IPv4 address : 192.168.137.98
````

![](http://i.imgur.com/1qOQBtr.png)

![](http://i.imgur.com/FxKd4yg.png)

![](http://i.imgur.com/MP48leg.png)

![](http://i.imgur.com/PTprQ0L.png)

![](http://alinanco.imgur.com/all/)

## Supported IoT cloud platforms

### IBM Bluemix

IBM Bluemix quickstart allows to directly send and visualize your data without having to register, a truly plug and play platform service.

````
Rime configured with address 00:12:4b:00:06:15:ab:25
 Net: sicslowpan
 MAC: CSMA
 RDC: nullrdc

Zolertia MQTT client
  Broker IP:    ::ffff:b8ac:7cbd
  Broken port:  1883
Connecting to the WSN network... 

Started MQTT webserver for provisioning
Warning: No hardcoded Auth User
Warning: No hardcoded Auth Token
Client: not found in flash

IBM bluemix process started
  Client ID:    d:quickstart:Zolertia:00124b15ab25
  Data topic:   iot-2/evt/data/fmt/json
````

![](http://i.imgur.com/K3rtRtE.png)

### Relayr.io

````
Contiki-3.x-2283-gcebe6c5
Zolertia RE-Mote platform
Rime configured with address 00:12:4b:00:06:15:ab:25
 Net: sicslowpan
 MAC: CSMA
 RDC: nullrdc

Zolertia MQTT client
  Broker IP:    ::ffff:36ab:7f82
  Broken port:  1883
Connecting to the WSN network... 

Started MQTT webserver for provisioning
Warning: No hardcoded Auth User
Warning: No hardcoded Auth Token
Client: not found in flash
No client information found!
Awaiting provisioning over the httpd webserver
````

![](http://i.imgur.com/PVa4On5.png)

![](http://i.imgur.com/Ma96LtK.png)

![](http://i.imgur.com/iikexu5.png)

![](http://i.imgur.com/JBbqFUs.png)

![](http://i.imgur.com/xHlv7vQ.png)

![](http://i.imgur.com/t9CzEgS.png)

![](http://i.imgur.com/BxcJ9pm.png)


````
No client information found!
Awaiting provisioning over the httpd webserver
Client: New Auth User config --> fee8c814-6c31-4469-9bd8-54e3a6ff10cb
Client: saved in flash (MW 0xABCD, CRC16 59049, len 124)
Auth User --------------> fee8c814-6c31-4469-9bd8-54e3a6ff10cb
Auth Token -------------> 
Pub Interval -----------> 45
*** New configuration over httpd
Client: New Auth Token config --> d51S7bd1Eh5i
Client: saved in flash (MW 0xABCD, CRC16 28316, len 124)
Auth User --------------> fee8c814-6c31-4469-9bd8-54e3a6ff10cb
Auth Token -------------> d51S7bd1Eh5i
Pub Interval -----------> 45
*** New configuration over httpd
Configuration found, continuing...

Relayr process started
  Client ID:    00124b15ab25
  Data topic:   /v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/data
  Cmd topic:    /v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/cmd
````



````
Client: Publish [{"meaning":"ID","value":"Zolertia RE-Mote"},{"meaning":"core_temp","value":"35.71"},{"meaning":"battery","value":"3.29"},{"meaning":"ADC1","value":"2.32"},{"meaning":"ADC3","value":"1.50"},{"meaning":"uptime","value":"1146"},{"meaning":"parent","value":"fe80::212:4b00:616:f42"},{"meaning":"rssi","value":"-48"}] to /v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/data
````

````
RE-Mote: ...and button released!
Relayr: Alarm! button_pres --> 12
Client: Publish [{"meaning":"button_pres","value":12.00}] to /v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/data
````

````
MQTT - Got PUBLISH, called once per manageable chunk of message.
MQTT - Handling publish on topic '/v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/cmd'
MQTT - This chunk is 35 bytes
Client: Application received a publish on topic '/v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/cmd'. Payload size is 35 bytes. Content:

Relayr: Pub Handler, topic='/v1/fee8c814-6c31-4469-9bd8-54e3a6ff10cb/cmd' (len=44), chunk='{"name":"leds_toggle","value":true}', chunk_len=35
Relayr: Command received --> toggle LED
````

### TheThings.io

````
Contiki-3.x-2283-gcebe6c5
Zolertia RE-Mote platform
Rime configured with address 00:12:4b:00:06:15:ab:25
 Net: sicslowpan
 MAC: CSMA
 RDC: nullrdc

Zolertia MQTT client
  Broker IP:    ::ffff:36ab:7f82
  Broken port:  1883
Connecting to the WSN network... 

Started MQTT webserver for provisioning
Warning: No hardcoded Auth User
Warning: No hardcoded Auth Token
Client: not found in flash
No client information found!
Awaiting provisioning over the httpd webserver
````

![](http://i.imgur.com/KMVCtHk.png)

![](http://i.imgur.com/8ZKf82E.png)

![](http://i.imgur.com/bId9aMx.png)

![](http://i.imgur.com/2CRu9QR.png)

![](http://i.imgur.com/NE6lvFF.png)

![](http://i.imgur.com/rE6mFzz.png)

````
Client: New Auth User config --> oR_GWgW1A5clNAEy7sFHNejXTl0z1XdnD89KXk9D-RI
Client: saved in flash (MW 0xABCD, CRC16 65531, len 120)
Auth User --------------> oR_GWgW1A5clNAEy7sFHNejXTl0z1XdnD89KXk9D-RI
Auth Token -------------> 
Pub Interval -----------> 45
*** New configuration over httpd
Configuration found, continuing...

The Things.io process started
  Client ID:    00124b15ab25
  Data topic:   v2/things/oR_GWgW1A5clNAEy7sFHNejXTl0z1XdnD89KXk9D-RI
  Cmd topic:    v2/things/oR_GWgW1A5clNAEy7sFHNejXTl0z1XdnD89KXk9D-RI/cmd
````

![](http://i.imgur.com/OH1pX0H.png)

![](http://i.imgur.com/i0V4Y1C.png)

![](http://i.imgur.com/sjEyUzr.png)