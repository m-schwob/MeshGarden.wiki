# Soil Moisture Sensing

## A little About Soil Moisture Measuring 
Soil moisture measurement is a measurement of the relative amount of water in the soil. Is a complicated task since there are a lot of unknown parameters and parasitic effects involve in the process. That make it hard get an accurate and reliable measurements for long period of time (weeks, months) and sometime even for short time measurement. Some of those are:
- Unknown saltiness of the water and the soil.
- The type and/or materials of the soil and its properties is usually unknown or hard model precisely.
- Parasitic effect such an corrosion and polarization that change the electrical response of the sensor and in some case can also damage it.
- Sensors are working under hard environment of water,sun etc.

Soil moisture can be measure in large scale (for example fields) using satellite or cosmic rays. In site scale it can be measure by converting a property of the soil into electrical value witch can be measure. The common basic methods are:
1. Resistance
2. Dialectic permittivity
3. Thermal conductivity

The first methods, resistance, simply measures the resistance of the soil and water mixture by stacking two probes in the soil and measuring the resistance between. This method suffer from inaccuracy and instability since the conductivity depends on the ion in the water which is not constant and change over time. In additional, the probes suffers from corrosion problem.
The third method, Thermal conductivity, measure the rate of hit absorbed in the soil. This method require more complex tools then the other methods.
The second method, dialectic permittivity, use the soil as dialectic material by inserting insulated probes into the soil and forming a capacitor that change its capacitance by the the amount of water in the soil. There is three technique to measure the the soil moisture by the change of this capacitance. 
1. Capacitance - the direct technique, charging and the capacitor and measuring its capacitance.  
2. Time domain refractometry (TDR) - measuring the charge time of the capacitor in different frequencies witch also help to reduce errors from soil salinity.
3. Frequency domain sensors (FDR) - measuring the frequency of circuit that contains the sensor and relating it to water content. 
Capacitor based soil moisture sensors suffer from polarization of ions  near the prob which cause inaccurate reading over time. To rescue this effect, the frequencies used most be higher then 50Mhz which required more expansive hardware.


## Our Choice
Our project intend to bring low cost solution for measuring soil moisture in a network of multiple plants. How far that our search goes, there is no low cost sensors available today that perform an aculeate measurement of soil moisture. But we have few facts that will help us to get the result we want in a low cost (some of those also make some challenges):
- We don't want to be depends on the properties of the water and soil. 
- Most important, we are not trying to measure the amount of water, we just need to know if there is some, or none (or an ruff estimation in between).
- WE don't need an accuracy of a lab or commercial, just something that works for community uses.
With that and some calibration (and helping the user to easily preform calibration), we should be able to get a satisfying results.

Comparing the options ready in the market, we decide to use the capacitive sensor "Capacitive Soil Moisture Sensors V1.2" which come with a very low price and many recommendations from many users.
The sensor base on TLC555 timer IC which work in 1.5Mhz, 34% duty cycle. The sensor powered by of 3.3-5V supply input and has a build in regulator on board. It consume about 5mA so it can also be powered by I/O pins of some micro-controller so it can be easily turn off when not in use to preserve power. The official output of the sensor is 0-3V which determined by the 3V output of the %%% IC. The simplicity of the sensor make it very easy to use for IOT projects.

> Note that some old modules come with older NE555 timer IC which run at lower frequency of 370Khz.

![Schematics](https://edwardmallon.files.wordpress.com/2020/10/2021-03-04_updatedsoilsensorschematic-2.jpg)

As the schematic shows, the resistors and capacitors C1,C3,R2,R3 use to set the frequency and the duty cycle of the 55% IC output. The square wave output of the IC going then into RC filter where the capacitance sensor do its magic. The resistor R1 choose to set IC frequency in the transient rance of the filter. Doing that, the output of the filter change its amplitude as the capacitance of the probe changes. Another way to think about it is that the change in the capacitance "move" the filter right and left in the frequency domain.
The triangle waves in the output of the sensor are then going into the peak detector circuit which stores the peak voltages of the triangle to maintain steady analog in the output. 

> Note that the peak detector circuit contains a Schottky diode so the max analog output is actually 2.7V (~0.3V drop on the diode) 

The frequency of 1.5Mhz is much lower the the 50Mhz mention before. But base on experience of other users it should be ok for most cases and we will try to apply (if we will have the time) some method to determinate and handle the polarization issue. 


## The problem
To reduce the system cost, we want to base our system on esp8266 micro-controllers (esp32 will be supported too). The problem is the the esp8266 analog input has rang of 0-1V which is lower then the output of the sensor. The obvious solution of voltage divider in the output of the sensor is not so obvious in this case as will be explained. After digging and thinking, we came with short list of solutions.

1. Output Voltage Divider - since the peak detector circuit has an 1M ohm resistor between the output and ground so any voltage divider will lower the output resistance causing capacitor C4 to discharge too fast. To solve that, the voltage divider will require using high value resistors of tens or hundreds Mohm. Those resistors are hard to get and relatively expensive.
2. External ADC - this solution will surly work and also can be useful in case we need additional ADC for our micro-controller. It can also help us to get more accuracy ADC reading by giving more bits and also differential input in some ICs. Those Ics are expensive  relatively to the sensor.
3. Replacing the 555IC - replacing the 555 timer with equivalent such as TLC551 which gives output of ~1V max. This is also expensive relatively to the sensor.
4. Altering the RC filter - by adding a resistor parallel to the probe, voltage divider can be apply forcing down the output voltage of the filter (adding all pass filter before the RC filter). This required analyzing the filter and maybe calculating a new value for resistor R1 to make sure the the 1.5Mhz frequency stays in the transient range of the filter. Beside the low cost of that solution, the benefit will be that we can customize the range of the sensor output voltage to get the maximum accuracy. We  can get that by measuring the probe max and min capacitance values and taking in account the zener diode (which seems to be not taken into account in the original board).
5. Altering the sensor circuit - by replacing capacitor C3 with the prob and removing the output RC filter and the peak detector circuit, the function of the circuit change to output variable frequency ss function of the prob capacitance (since C3 is responsible of setting the output frequency of the IC). That will requires calculating R1,R3,C1 to get an output frequencies range which the esp8622 can measure/count (easy calculation). The benefit is digital output (that fit th I/O voltage) which is much more immune to noises and freed our only analog input. The down side is that it will have to use much lower frequency of tens to hundreds khz since the esp8266 does not have HW counter and it frequency mesuring/counting is seems to be limited (I could not find any good information of real limit). As result, the polarization effect will probably be an issue (as shown in one of the references).
    > Since we don't need to run the sensor all the time, we may be able to run measure by running loop that take all CPU time for short period while disabling all interrupts (possible?) and read the digital input constantly in that period. ESP8266 clock is 80/160Mhz so we may get good enough results. But I could'nt find reliable information on that and it must be tested first.


Some general notes:
> Note that some of those solutions has the issue that a fail in the circuit can be result in voltage higher the 1V on the analog pin and may damage the micro-controller. That can be solved by adding an protection circuit such an zener diode.

> In all cases we can try to improve our readings by changing the frequency of the sensor in real time and comparing the results to detect and handle polarization effect.

> We can also try to detect the polarization effect by measuring the temperature of the soil and it to the moisture reading. But it a long shot.



### References 
[Guide: Best soil moisture sensor for Arduino](https://theplantbot.com/best-soil-moisture-sensor-for-arduino/)

[Hacking a Capacitive Soil Moisture Sensor (v1.2) for Frequency Output](https://thecavepearlproject.org/2020/10/27/hacking-a-capacitive-soil-moisture-sensor-for-frequency-output/)

[Soil moisture sensors - How they work. Why some are not research-grade](https://www.metergroup.com/en/meter-environment/measurement-insights/tdr-fdr-capacitance-compared)

[Question about ESP8266 high freq counting - All About Circuits](https://forum.allaboutcircuits.com/threads/high-frequency-counter-in-esp8266-not-using-interrupt.182804/)



An Article that looks very promising but I don't have access to it yet: 

[Arduino-based smart irrigation using water flow sensor, soil moisture sensor, temperature sensor and ESP8266 WiFi module](https://ieeexplore.ieee.org/abstract/document/7906792?casa_token=Yz6k3WqnheMAAAAA:_QqmzYmjFHx6unWKbfhWT1ELlYEAi25EYl41wtFpf9u62n6ljoGTI9TrjTrus3oDlfDMlg)



A little a out the scope but may show the potential of soil temperature measurement for detecting the polemizing effect:

[Estimation methods for thermal conductivity of sandy soil with electrical characteristics](https://www.sciencedirect.com/science/article/pii/S0038080616301032)



Staff that I didn't have enough time to go into but may be useful:

[Capacitive Soil Moisture Sensor Calibration with Arduino](https://makersportal.com/blog/2020/5/26/capacitive-soil-moisture-calibration-with-arduino)

[Calibration and Validation of a Low-Cost Capacitive Moisture Sensor to Integrate the Automated Soil Moisture Monitoring System](https://www.mdpi.com/2077-0472/9/7/141/htm)

[Designing Low-Cost Capacitive-Based Soil Moisture Sensor and Smart Monitoring Unit Operated by Solar Cells for Greenhouse Irrigation Management](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8399650/)

[Characterization of Low-Cost Capacitive Soil Moisture Sensors for IoT Networks](mdpi.com/1424-8220/20/12/3585)
