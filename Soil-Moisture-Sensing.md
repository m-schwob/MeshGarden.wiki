# Soil Moisture Sensing

Soil moisture measurement is a measurement of the realitive amount of water in the soil. Is a complicated task since there are a lot of unknown parameters and parasitic effects involvs in the process. That make it hard get an accurate and reliable measurements for long period of time (weeks, months) and sometime even for short time measurement. Some of those are:
- Unknown sality of the water and the soil.
- The type and/or metrials of the soil and its properties is usually unknown or hard model precisely.
- Parasitic effect such an corusion and polarization that change the electrical response of the sensor and in some case can also damage it.
- Sensors are working under hard environment of water,sun etc.

## AM2302 (DHT22) - Digital-output relative humidity & temperature sensor/module

### General
- 3.3-5.5V supply.
- power consumption:
    - sleep mode: 10uA (at 3.3V supply)
    - measurement mode: 500uA (at 5V supply, no specs for 3.3V)
- the sensor is at measurement mode only when data is requested. rest of the time the sensor is in sleep mode.
- With 3.3V supply voltage, cable length shall not be greater than 100cm. 
- Minimum sampling time is 2 second.

### Measurement parameters:
| Parameter   | Symbol | units |   Rang   | Resolution |      Accuracy      |
| ----------- | :----: | :---: | :------: | :--------: | :----------------: |
| Temperature |   T    |   °C   | -40 - 80 |    0.1     | ±0.5 typ, ±1 max |
| Humidity    |   RH   |  %RH  | 0 - 99.9 |    0.1     |     ±2 at 25°C     |

> Note: accuracy may change in different ranges. See [AOSONG datasheet - detailed] for more details. 

### Communication
- Digital single-bus communication with 40 bit message data.
- 16Bit resolution for each T and RH (the remain 8 bit are check-sum bits)
- Each 16Bit value is 10 times the actual temperature value.

### Calibration 
The sensor is calibrated permanently by the manufacturer and can not be re-calibrated in any physical sense. However, it is possible (but not easy) to build build a look-up correction transformation, refer to [Calibration] for more information.
There is a "Resume Processing" procedure mention in the [datasheet][AOSONG datasheet - detailed] which can recover calibration in case of drift. The procedure is very long, require extreme environment conditions, and will accelerate the aging of the sensor if preform many times. 

 

### Peripheral Components:
| Component       | Connection          | Note         |
| --------------- | ------------------- | ------------ |
| 100nF capacitor | between VDD and GND | input filter |
| 5.1kΩ resistor  | between VDD and SDA | pull-up      |


### References:
- [short datasheet](https://cdn-shop.adafruit.com/datasheets/Digital+humidity+and+temperature+sensor+AM2302.pdf)
- [AOSONG datasheet - detailed]
- [DHT11, DHT22 and AM2302 Sensors compare and guide](https://w3.braude.ac.il/wp-content/uploads/2021/03/DHT11_22.pdf)
- [Calibration]

[AOSONG datasheet - detailed]:https://files.seeedstudio.com/wiki/Grove-Temperature_and_Humidity_Sensor_Pro/res/AM2302-EN.pdf
[Calibration]: https://www.kandrsmith.org/RJS/Misc/Hygrometers/calib_dht22.html
