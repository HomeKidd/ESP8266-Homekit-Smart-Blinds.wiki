# Under uploading

# Hardware setup

### List of parts

[Hot Air Soldering Gun](https://s.click.aliexpress.com/e/_dSfhnwg)<br/>


[USB TTL adapter](http://s.click.aliexpress.com/e/D43l1Z3w)<br/>
[NodeMCU](http://s.click.aliexpress.com/e/bnbID3I0) or [Wemos D1 Mini](http://s.click.aliexpress.com/e/cNs6B9UU)<br/>
[ULN2003 Stepper Controller](https://s.click.aliexpress.com/e/_dTZ6hut)<br/>
[28BYJ-48 **5V** Stepper Motor](https://s.click.aliexpress.com/e/_dXPiHuv)<br/>
[BH1750 Light Sensor (with Lens)](https://s.click.aliexpress.com/e/_dTwkemh)<br/>
[Jumper cables](http://s.click.aliexpress.com/e/bL5BmYl2)<br/><br/>

### Connections for v2.x.x

* I2C bus pins for BH1750 Light Sensor on ESP12E/F boards are `GPIO5 - SCL` and `GPIO4 - SDA`. If you are using Wemos D1 mini, I2C pins are `SCL - D1` and `SDA - D2`!


* This sensor also has an option for resetting to factory default. Long pressing for 10 seconds a button connected to `GPIO0 and GND` will reset the ESP!

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor-Elgato-Eve-Room/raw/master/images/v200_wirifng.png" width="650"> </br></br>

### Schematic

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Air-Quality-Sensor/raw/master/images/IAQ_scfhematic.png" width="650"> </br></br>


------

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)