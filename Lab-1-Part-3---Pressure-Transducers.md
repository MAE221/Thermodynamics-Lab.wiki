### A Sensor for the Measurement Pressure

## Objectives

* Explore the uses of a pressure sensor
* Understand a U Tube Manometer
* Explore the Maximum Inspiratory Pressure (MIP) and Maximum Expiratory Pressure (MEP) you can achieve with your lungs
* Record max MIP and MEP using your Photon
* Finish the [worksheet](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part3/work%20sheet%203.docx)

## Introduction

The last sensor we are going to explore is a pressure transducer. The P-V-T diagram of phase change forms the basis for thermodynamics. How materials exist as solids, liquids, and vapors and co-exist are a locus of all equilibrium states of materials. This exercise will familiarize you with pressure measurements. The three parts of this kit will culminate in a P-V-T diagram of an ideal gas.

## A Verticle U-Tube Manometer

The Vertical U-Tube Manometer is an inexpensive and common differential pressure measurement device. A clear tube is bent into a U shape and 1/2 filled with a liquid of known density. One end of the tube is connected to an area of unknown pressure and the other end left open to the atmosphere or connected an area where the pressure is known. 

<p align="center">
    <img width="20%" height="20%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part3/manometer.PNG"> 
</p>
<p align="center">
   <b>Figure 1 <br> A verticle u-tube manometer</b> 
</p>

The pressure difference measured can be calculated as:
<p align="center">
  <img width="15%" height="15%" src="
https://render.githubusercontent.com/render/math?math=P_d = \rho gh">
</p>
<p align="center">
  <b>Equation 1</b>
  <br>
  <i>P<sub>d</sub></i> = Pressure(Pa); <i>&rho;</i> = Density of the liquid in the U-Tube (water 997 kg/m<sup>3</sup></i>) ; <br> <i>g</i> = Acceleration of gravity (9.81 m/s<sup>2</sup></i>); <i>h</i> = Height of the liquid (m)
</p>

## Setting up a Pressure Sensor

For the purposes of this lab, we are using a Honeywell SSCSNBN005PDAC5 pressure sensor. The name tells us a lot about the type of pressure sensor we are using. SSC means that the pressure sensor is standard accuracy, compensated/amplified. The S tells us that it is a single inline pin sensor. The NB tells us that it is a specific type of sensor with two ports. The N tells us that it only operates using dry gases (meaning you should probably not get any water into the sensor). The 005PD tells us that the differential pressure range for the sensor is ±5 psi (±34473.8 Pa). The AC tells us that it outputs an analog signal using a specific transfer function. The 5 tells us that it works with 5V. For the purposes of this experiment, it's also good to know that the accuracy of this sensor is ±2%. For more information regarding this pressure sensor and other pressure sensors, check out the [datasheet](https://www.mouser.com/datasheet/2/187/honeywell-sensing-trustability-ssc-series-standard-1095240.pdf)for this sensor.

Insert the pressure sensor into the breadboard. Wire it up according to Figure 2.
Connect the tubing provided to the bottom port. 

**NOTE**: This is a differential (± 5psi) sensor meaning it compares one port to the other. If both ports are at the same pressure the output voltage should be nominally half the supply voltage (in this case 5 volts). + 5psi = 5 volts and – 5psi = 0 volts.

<p align="center">
    <img width="100%" height="100%" src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab1Part3/new%20pressure%20sensor.PNG"> 
   <img width="100%" height="100%" src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab1Part3/pin%20layout%20table.PNG"> 
</p>
<p align="center">
   <b>Figure 2</b> 
</p>

**NOTE**: The output type is analog.

Exhale into the tube to measure your maximum expiratory pressure (MEP). Inhale to measure your maximum inspiratory pressure (MIP). Record the output voltages using your multimeter. Measure at least 5 times.

<p align="center">
  <img width="70%" height="70%" src="
https://render.githubusercontent.com/render/math?math=P_{app} = P_{min} %2B \frac{P_{max} - P_{min}}{0.8} \times (\frac{V_{out}}{V^{%2B}} - 0.1)">
</p>
<p align="center">
  <b>Equation 2</b>
  <br>
  <i>P<sub>max</sub></i> = +34473.8 Pa; <i>P<sub>min</sub></i> = -34473.8 Pa; <i>V<sup>+</sub></i> = 4.8V; <i>V<sub>out</sub></i> = sensor output voltage; <br> <i>P<sub>app</sub></i> = pressure difference detected
</p>

## Use your Photon to Measure Pressure

Since the Photon can only measure a max of 3.3V, you will have to construct a voltage divider to take the 5V output from the pressure sensor down to 3V. Refer to Lab 1 Part 1 manual's section regarding voltage dividers. It’s a good idea not to use resistors smaller than 1kΩ. The output for the pressure sensor connects to R1. The junction of R1 and R2 connects to analog input port of your Photon. Don’t forget to connect the other side of R2 to Ground. Create a program using [pressureSensor.m](https://github.com/MAE221/Thermodynamics-Lab/wiki/presssureSensor.m) that takes in the voltage and converts it to the correct voltage using the voltage divider equation. We have provided you a function to help you convert this voltage into pressure. How does the data you took by hand compare with the Photon data? Does the calibration curve look weird or different than what you expected? Why? (Hint: look at y-intercept)

## Notes on Constructing the Circuit

### Using Multimeter to Measure Pressure:
1. Connect the tube to the inlet of the pressure sensor.

<p align="center">
    <img width="30%" height="30%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part3/pressure%20sensor.png"> 
</p>
<p align="center">
   <b>Figure 3 Pressure sensor</b> 
</p>

2. Insert all four pins into the breadboard.

3. Set the multimeter to 20V.

4. Note that the output voltage is an analog signal. So connect pin 2 with the Vin from photon (5V); connect pin 4 with the GND from photon; pin 3 outputs the voltage signal based on the pressure input into the sensor which you are going to measure. So connect pin 3 with the red probe of the multimeter (mAVΩ). You also need to connect the black probe of the multimeter (COM) to the GND from photon as well. Don't connect pin 1 to anything. Put a 10KΩ resistor between pin 3 and GND to protect the circuit. Now the multimeter should display the voltage output by the pressure sensor.
<p align="center">
    <img width="70%" height="70%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part3/multimeter_pressure.jpg"> 
</p>
<p align="center">
   <b>Figure 4 Use multimeter to measure the pressure</b> 
</p>
<p align="center">
    <img width="40%" height="40%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part3/circuit.jpg"> 
</p>
<p align="center">
   <b>Figure 5 Use multimeter to measure the pressure (2)</b> 
</p>

### Using Photon To Measure the Pressure

1. You still need to connect pin 2 with the VIN and pin 4 with GND. Now you also need to use photon to measure the voltage output from pin 3. The Photon can only measure voltage within 3.3V, so you need to build a voltage divider. You can use two 10KΩ resistors to divide the voltage by half. 

2. Now connect pin 3 with to one of the resistors, say R1. Connect R1 and R2. Then connect R2 with the GND. You need to measure the voltage on R2, so connect the junction of R1 and R2 with an analog pin from photon. In this way, you can sample the voltage signal and use MATLAB to process the data.
<p align="center">
    <img width="70%" height="70%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part3/photon_pressure.jpg"> 
</p>
<p align="center">
   <b>Figure 6 Use photon to measure the pressure</b> 
</p>





