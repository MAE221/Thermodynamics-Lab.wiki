# Objectives

* Understand the relationship between Pressure, Volume and Temperature for ideal gases
* Record and plot PVT data using your Photon (template MATLAB script: [PVT_diagrams.m](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/PVT_diagrams.m))
* Complete this [worksheet](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/Lab4.docx)

# Materials

* Breadboards (x2 recommended)
* Photon
* 150 mL syringe with thermistor
* 015PDAA5 pressure sensor
* ICL7660 voltage convertor
* AD623 operational amplifier
* 10 uF capacitors (x2)
* 10 kΩ resistors (x3)
* 4.7 kΩ resistor (or similar value)
* wires

# Introduction

In this experiment, you will use a syringe to take simultaneous measurements of the temperature and pressure of a gas (air) as it is compressed. 
The temperature is measured by a thermistor built into the base of the syringe whose response time is approximately half a second. 
The pressure is measured using a pressure transducer. 

The Ideal Gas Law describes the equation of state for ideal gases; it relates the state variables of pressure, temperature and volume to one another. 
The Ideal gas equation can be written in terms of moles as: 

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=PV = n\overline{R}T">
</p>
<p align="center">
  <b>Equation 1</b>
</p>

where <br/>
<img src="https://render.githubusercontent.com/render/math?math=P=\text{absolute pressure}\hspace{3mm}[kPa]"><br/>
<img src="https://render.githubusercontent.com/render/math?math=V=\text{volume}\hspace{3mm}[m^3]"><br/>
<img src="https://render.githubusercontent.com/render/math?math=n=\text{number of moles}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=\overline{R}=\text{universal gas constant}=8.314 \frac{kPa \times L}{mol \times K}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=T=\text{absolute temperature}\hspace{3mm}[K]"><br/>

It may also be written in terms of mass; by definition mass is the product of the number of moles (n) of a gas and the molecular mass (M) of the gas. 
Equation 2 shows the ideal gas law in terms of mass: 

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=PV = mRT">
</p>
<p align="center">
  <b>Equation 2</b>
</p>

where <br/>
<img src="https://render.githubusercontent.com/render/math?math=P=\text{absolute pressure}\hspace{3mm}[kPa]"><br/>
<img src="https://render.githubusercontent.com/render/math?math=V=\text{volume}\hspace{3mm}[m^3]"><br/>
<img src="https://render.githubusercontent.com/render/math?math=m=\text{mass of gas}\hspace{3mm}[kg]"><br/>
<img src="https://render.githubusercontent.com/render/math?math=R=\text{gas constant of the gas}=\frac{\overline{R}}{M}\hspace{8mm}"><img src="https://render.githubusercontent.com/render/math?math=R_{air}=0.287 \frac{kJ}{kgK}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=T=\text{absolute temperature}\hspace{3mm}[K]"><br/>

From the Ideal Gas Law, one can derive special cases for different processes. 

Boyle’s Law states that the volume of a given amount of gas is inversely related to pressure when temperature is constant.

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=P_1 V_1=P_2 V_2">
</p>
<p align="center">
  <b>Equation 3</b>
</p>

Charles’s Law states that the volume of a given amount of gas at constant pressure is directly proportional to its temperature.

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=\frac{V_1}{T_1}=\frac{V_2}{T_2}">
</p>
<p align="center">
  <b>Equation 4</b>
</p>

Gay-Lussac’s Law states that for a given mass and constant volume of an ideal gas the pressure exerted on the sides of the container is directly proportional to its absolute temperature.

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=\frac{P_1}{T_1}=\frac{P_2}{T_2}">
</p>
<p align="center">
  <b>Equation 5</b>
</p>

Avogadro’s Law states that the volume occupied by an ideal gas is directly proportional to the number of molecules of the gas in the container.

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=\frac{V_1}{n_1}=\frac{V_2}{n_2}">
</p>
<p align="center">
  <b>Equation 6</b>
</p>

where n is equal to the number of molecules of gas (or the number of moles).  

Combining Equations 3 – 6:

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=\frac{P_1 V_1}{T_1}=\frac{P_2 V_2}{T_2}">
</p>
<p align="center">
  <b>Equation 7</b>
</p>

This is a good approximation for most gases under moderate pressure and temperature conditions. 

# Setting up the Electronics for the PVT Apparatus

Your kit contains a 150 mL syringe and a cap. The combined volume is approximately 180 mL. 
The cap is instrumented with a thermistor (which is simply a resistor that changes resistance proportional to temperature). 
The pipe fitting connects to a pressure sensor. 
You will be using a +/- 15 psi sensor shown in Figure 1.

<p align="center">
  <img width="80%" height="80%" src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab1Part4/pressure_sensor.png" alt="pressure_sensor">
</p>
<p align="center">
  <b>Figure 1</b>
</p>

# Measuring Pressure

Construct a circuit using the [ASDXRRX015PDAA5](http://www.farnell.com/datasheets/1765461.pdf) pressure sensor, following the analog output in Figure 1. 
Pin 2 of the sensor connects to the +5V from your Photon, and Pin 4 of the sensor connects to the GND on the Photon. 
Pin 3 is the output of the pressure sensor and connects to analog input A0 on the Photon.  

Move the plunger of the syringe to the 150mL position. 
Use the 1/16" inner-diameter tube to connect the top port (port 1) of the pressure sensor to the cap on the syringe. 

As noted in the datasheet, this pressure sensor has the same transfer function as the one from [Lab 1 Part 3](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1-Part-3---Pressure-Transducers) (see Equation 2). 
However, the pressure range for this sensor is ±15 psi and the accuracy is ±2%. 

# Measuring Temperature

Construct the circuit in Figure 2. 
This circuit has 3 parts. 
Part 1 is changing the single voltage supply from the Photon to a dual supply using the [ICL7660](https://datasheets.maximintegrated.com/en/ds/ICL7660-MAX1044.pdf). 
Part 2 is wiring the amplifier using the [AD623](https://www.analog.com/media/en/technical-documentation/data-sheets/ad623.pdf), which is the same op-amp we used in [Lab 1 Part 2](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1-Part-2---Thermocouples). 
Part 3 is using the thermistor embedded in the cap in a voltage divider on pin 2 of the amplifier and a reference voltage divider on pin 3. 

A thermistor is simply a resistor whose resistance is dependent on temperature (more dependent than standard resistors). 
The thermistor we are using is RL0503-5820-97-MS. 
This [datasheet](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/NTC_Type_MS_Datasheet.pdf) states the accuracy is ±1C at 25C, and we can assume this accuracy for the range of temperatures we will be measuring. 
The relation between resistance and temperature is detailed in this [datasheet](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/TempResistanceCurvesGuide.pdf), but this function is already provided for you in the MATLAB script. 

<p align="center">
  <img width="80%" height="80%" src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab1Part4/temperature_circuit1.png" alt="temperature_circuit">
</p>
<p align="center">
  <b>Figure 2: Temperature Measurement Circuit</b>
</p>

## Notes on constructing the circuit

You may want to use one breadboard for the Photon and pressure sensor and the other for the circuit in Figure 2. 
The breadboards should snap together. 

### Part 1

C1 and C2  are electrolytic capacitors so polarization is important. 
Notice that C1 positive leg (longer) connects to pin 2 and the negative leg (shorter) connects to pin 4. 
C2 positive leg (longer) connects to GND and the negative leg (shorter) connects to pin 5. 
The negative/GND leg of the capacitor has the light color strip. 

The +/- 5 volt output are pins 8 and 5 respectively. 

### Part 2

Connect the + and - output of the ICL7660 pins 8 and 5 to the + and – input pins 7 and 4 on the AD623. 
This is the power for the amplifier. 

Rg is the gain resistor 4.7kΩ (yellow-pink-red). 
Connect it from pin 1 to 8.

Ground (GND) pin 5. 

Pin 6 is the amplified output that connects to the analog input AI1 of the Photon. 

Pins 2 and 3 are the signals to be compared and the difference amplified. 

### Part 3

Construct 2 voltage dividers. 
The first divider will be the thermistor as R1 and a 10kΩ resistor as R2 (brown-black-orange). 
The junction of these two components connects to pin 2 of the AD623. 
The second divider acts as a reference. 
Connect the junction of these two resistors to pin 3 of the AD623. 

Remember to connect the +5 and GND of both dividers as shown in Figure 2. 

# The PVT Apparatus

<p align="center">
  <img width="80%" height="80%" src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab1Part4/PVT_apparatus.png" alt="PVT_apparatus">
</p>
<p align="center">
  <b>Figure 3: PVT Apparatus</b>
</p>

# The Experiment

At this point you should have the thermistor connected to the temperature measurement electronics and the pressure tube connected to the sensor, as shown in Figures 4 and 5.

Edit [PVT_diagrams.m](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/PVT_diagrams.m) to record the increase in pressure and temperature with your Photon. 
If you need help with coding in MATLAB, refer to the [MATLAB Tutorial](https://github.com/MAE221/Thermodynamics-Lab/wiki/MATLAB-Tutorial). 

Take at least 4 measurements over a range of volumes (we recommend 180, 160, 140, 120 mL). 
Note that the cap adds 30 mL to the reading on the syringe. 
The uncertainty in the volume measurement is half of the smallest increment marking (±2.5 mL). 
This is the data you need to complete the [worksheet](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/Lab4.docx). 

If you need help with the uncertainty calculations, you can reference the error analysis section of the [Technical Report Guidelines](https://github.com/MAE221/Thermodynamics-Lab/wiki/Technical-Report-Guidelines). 

### Tip

Make sure the cap is pressed firmly on the syringe, and hold the cap in one hand while compressing the plunger. 
If the cap pops off just reinstall it firmly on the syringe. 
To readjust the plunger disconnect the tube from the pressure sensor first, then reconnect it for your next data point. 

<p align="center">
  <img width="80%" height="80%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/Lab1Part4_circuit_1.jpg" alt="PVT_circuit_1">
</p>
<p align="center">
  <b>Figure 4: PVT Circuit (1)</b>
</p>

<p align="center">
  <img width="80%" height="80%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part4/Lab1Part4_circuit_2.jpg" alt="PVT_circuit_2">
</p>
<p align="center">
  <b>Figure 5: PVT Circuit (2)</b>
</p>