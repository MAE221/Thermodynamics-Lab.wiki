### Pressure-Volume-Temperature Relationship for Ideal Gas

## Objectives

* Understand the relationship between Pressure, Volume and Temperature for at least 5 different changes in Volume
* Record and plot PVT data using your Photon

## Introduction

In this experiment, you will use a syringe to take simultaneous measurements of the temperature and pressure of a gas (air) as it is compressed. The temperature is measured by a thermistor built into the base of the syringe whose response time is approximately half a second. The pressure is measured using a pressure transducer. 

The Ideal Gas Law describes the equation of state for ideal gases; it relates the state variables of pressure, temperature and volume to one another. The Ideal gas equation can be written in terms of moles as: 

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
<img src="https://render.githubusercontent.com/render/math?math=P=\text{absolute temperature}\hspace{3mm}[K]"><br/>

It may also be written in terms of mass; by definition mass is the product of the number of moles (n) of a gas and the molecular mass (M) of the gas. Equation 2 shows the ideal gas law in terms of mass: 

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
<img src="https://render.githubusercontent.com/render/math?math=R=\text{gas constant of the gas}=\frac{\overline{R}}{M}\hspace{8mm}"><img src="https://render.githubusercontent.com/render/math?math=R_{air}=0.287 \frac{lJ}{kgK}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=P=\text{absolute temperature}\hspace{3mm}[K]"><br/>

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

where n is equal to the number of molecules of gas (or the number of moles)

Combining Eq 3 – 6

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=\frac{P_1 V_1}{T_1}=\frac{P_2 V_2}{T_2}">
</p>
<p align="center">
  <b>Equation 7</b>
</p>

It is a good approximation for most gases under moderate pressure and temperature conditions. 

5## Setting up the Electronics for the PVT Apparatus

Your kit contains a 150 mL syringe and a cap. The combined volume is approximately 180 mL. The cap is instrumented with a thermistor (which is simply a resistor that changes resistance proportional to temperature). The pipe fitting connects to a pressure sensor. You will be using a +/- 15 psi sensor shown in Figure 1.

<p align="center">
  <img width="30%" height="30%" src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab1Part1/Breadboard.jpg" alt="Breadboard">
</p>


## Measuring Pressure

Construct a circuit using the pressure sensor. Remember the 5 volts from your Photon connects to pin 2 of the sensor. Pin 4 of the sensor connects to the GND Pin on the Photon and  Pin 3 of the sensor is the output. The output pin of the sensor connects to AI0 of the Photon. 

Move the plunger of the syringe to the 150mL position. 

Using the 1/16 id tube connect the top port (port 1) of the sensor to the cap on the syringe. 

## Measuring Temperature

Construct the circuit in Figure 2. This circuit has 3 parts. Part 1 is changing the single voltage supply from the Photon to a duel supply using the ICL7660. Part 2 is wiring the amplifier using the AD623. Part 3 is using the thermistor embedded in the cap in a voltage divider on pin 2 of the amplifier and a reference voltage divider on pin 3. 

# Singe octothorpe

