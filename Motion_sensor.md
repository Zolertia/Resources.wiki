# Motion sensor

The Motion sensor driver is compatible with most existing Motion and Presence sensor boards, that drive a pin low/high (or open collector) when presence is detected.  It has been tested on the following sensors:

* [IRTEC MS-360](http://www.irtec.com/en/pirtybvi.asp?PagNO=1&PcID=61&fxfID=54&Mde=V)
* [IRTEC MS-112LP](http://www.irtec.com/en/pirtybvi.asp?PagNO=1&PcID=61&fxfID=56&Mde=V)
* [IRTEC MS-320LP](http://www.irtec.com/en/pirtybvi.asp?PagNO=1&PcID=61&fxfID=55&Mde=V)
* [IRTEC MS-360LP](http://www.irtec.com/en/pirtybvi.asp?PagNO=1&PcID=61&fxfID=54&Mde=V)
* [Grove Seeedstudio PIR motion sensor module](http://www.seeedstudio.com/depot/PIR-Motion-sensor-module-p-74.html)
* [Grove Seeedstudio PIR sensor (blue)](http://www.seeedstudio.com/depot/Grove-PIR-Motion-Sensor-p-802.html)
* [Sparkfun PIR motion sensor (JST)](https://www.sparkfun.com/products/13285)

![](http://i.imgur.com/nvHCrY4.jpg?1)

## Technical details and documentation

Check the sensor specific documentation, as mentioned before all sensors from the above list should work, mind only changing the logic (pin low or high when presence is detected).  The requirements to use any of the sensors are:

* Use 3.3V or 5V (in this case you need to power the sensor from the RE-Mote when connected over USB, or externally).
* Detection range mmay vary depending on the sensor, and its orientation.

## Libraries and examples

The Contiki sensor library can be found at `platform/zoul/dev/motion-sensor.c`, check out the most updated version in [Contiki repository](https://github.com/contiki-os/contiki/blob/master/platform/zoul/dev/motion-sensor.c).

Depending on the pin logic (pin set high or low when presence), change the interrupt setting to `GPIO_DETECT_RISING` if high when presence is detected, or `GPIO_DETECT_FALLING` otherwise.

````
/* Configure interruption */
  GPIO_SOFTWARE_CONTROL(MOTION_SENSOR_PORT_BASE, MOTION_SENSOR_PIN_MASK);
  GPIO_SET_INPUT(MOTION_SENSOR_PORT_BASE, MOTION_SENSOR_PIN_MASK);
  GPIO_DETECT_RISING(MOTION_SENSOR_PORT_BASE, MOTION_SENSOR_PIN_MASK);
  GPIO_TRIGGER_SINGLE_EDGE(MOTION_SENSOR_PORT_BASE, MOTION_SENSOR_PIN_MASK);
  ioc_set_over(MOTION_SENSOR_PORT, MOTION_SENSOR_PIN, IOC_OVERRIDE_DIS);
  gpio_register_callback(motion_interrupt_handler, MOTION_SENSOR_PORT,
                         MOTION_SENSOR_PIN);
````

![](http://i.imgur.com/Mvy6cWU.jpg?1)

To test the Motion Sensor sensor follow the next steps

1. [Grab Contiki and prepare the development setup](https://github.com/Zolertia/Resources/wiki/RE-Mote#what-do-i-need-to-start-working-with-the-re-mote) (skip if you already have it)

2. Connect the sensor to the RE-Mote using the 3-pin cable as shown in the photo above.  This is a 3-pin connector with 2.54 mm pitch spacing, if you are to connect using a different cable than the one provided, check out the [[RE-Mote pin-out | RE-Mote#re-mote-pin-out]] and the [[connector information | RE-Mote#re-mote-on-board-connectors-pin-out]].

3. Compile the test example and program the RE-Mote:

````
cd examples/zolertia/zoul
make test-motion.upload && make login
````
