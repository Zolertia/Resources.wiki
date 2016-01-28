# SHT21/SHT25 Temperature and Humidity sensor

Available at [Zolertia store](http://zolertia.io/product/sensors/temp-humidity-sensor-sht21)

![SHT21 digital temperature and humidity sensor](http://i.imgur.com/MahjXsT.jpg?1)

## Technical details

* Digital temperature and relative humidity sensor, controlled over I2C.
* Supply voltage range: 2.1 to 3.6 V
* Energy consumption: 3.2µW (at 8 bit, 1 measurement / s)
* RH operating range: 0 - 100% RH
* Temperature operating range: -40 to +125°C (-40 to +257°F)
* RH response time: 8 sec (tau63%)

## Available documentation (manufacturer)

* [Datasheet (Sensirion)](https://www.sensirion.com/products/digital-humidity-sensors-for-reliable-measurements/humidity-temperature-sensor-sht2x-digital-i2c-accurate/)

## Libraries and examples

Both Sensirion's SHT21 and SHT25 sensors are driver compatible and share the same library.

The Contiki sensor library can be found at `platform/zoul/dev/sht25.c`, check out the most updated version in [Contiki repository](https://github.com/contiki-os/contiki/blob/master/platform/zoul/dev/sht25.c).

In Contiki the SHT25sensor has been ported in the 

![](http://i.imgur.com/dSCwjPx.jpg?1)
