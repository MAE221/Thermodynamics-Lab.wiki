# Objectives:
1)	Learn to use and explore the differences between “old-fashioned” and digital temperature, pressure, and displacement (used to calculate volume) sensors
2)	Calibrate these sensors
3)	Learn to capture and plot data, fit a curve using at least 4 data points
# Lab 2.1a: Temperature
## Background:
Dial thermometers contain a coil of bimetallic (made from 2 bonded metals that respond differently to heat) material connected to the indicator. As the coil heats up or cools down, the bimetallic strip coils tighter or looser, thus moving the indicator around the dial. The PASCO temperature sensor contains a standard 10kΩ at 25°C thermistor, a resistor whose resistance changes with its temperature. The temperature vs. resistance relationship for this particular thermistor is shown in Fig. 1:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Temp%20Resistance%20Graph%201.1a.png)

**Fig. 1: The Temperature vs. Resistance graph for this thermistor.**

_Taken from PASCO Stainless Steel Temperature Sensor Instruction Sheet [012-08060C]_

The thermistor is part of a voltage divider circuit (Fig. 2), so the readout from the sensor is a voltage. You will explore the relationship between temperature and voltage in this experiment.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Thermistor%20Circuit%20Diagram%201.1a.PNG)

**Fig. 2: A voltage divider circuit for a thermistor.**

## Materials:
-dial thermometer

-PASCO temperature sensor

-hot plate

-beaker

-LabView Analog 1Chan Graph VI

-pre-wired trainer board

-NI DAQ board

## Procedure:
Connect the PASCO temperature sensor to the receptor on the trainer board. Connect channel 1 on the trainer board to the Analog Input channel 0 on the DAQ. Select the correct DAQ channel from the dropdown menu in the VI. The temperature sensor should be RSE (Reference Single Ended).


Fill the beaker about 1/3 of the way up with ice, and pour in a small amount of deionized water. Place it on the hot plate, but do not turn the heat on. Place the dial thermometer inside the water, and verify that it reads 0°C (add more ice and stir until it does). 

Place the PASCO sensor inside the water as well, run the VI, and record the voltage reading and the dial thermometer reading (should be 0°C) in a table. At least 2" of the PASCO sensor should be submerged for accurate readings.

Turn on the hot plate, and begin heating the water up to 100°C (boiling). Record the temperature from the dial thermometer and the corresponding voltage from the PASCO sensor at a minimum of ten points (the more the better), including the readings at 0°C and 100°C. While the water is boiling, begin experiments 1.1b and 1.1c.

Repeat the experiment at least twice more. 

## Analysis:
Plot your data points in MATLAB or Excel, and fit a curve to them. You will notice that the temperature and voltage do not have a linear relationship, but rather that they will form a curve similar to the temperature vs. resistance curve (Fig. 1). This is because the 10kΩ thermistor’s resistance (Rt) and the voltage output (Vout) are proportional. They are related by the equation

Rt = Vout*Rref/(Vin-Vout)

where Vin is the reference voltage, 10VDC, and Rref is 13kΩ. We can use the Steinhart-Hart equation to convert from resistance to temperature. The equation takes the form

T(°C) = 1/(a + b*ln(R10) + c*ln(R10)^2 + d*ln(R10)^3) – 273.15

with R10 = Rt/10,000, and the coefficients provided by PASCO for this particular sensor are a = 3.35x10^-3, b = 2.56x10^-4, c = 2.38x10^-6, and d = 8.37x10^-8.