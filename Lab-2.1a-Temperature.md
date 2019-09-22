# Lab 2.1a: Temperature
## Background:
Dial thermometers contain a coil of bimetallic (made from 2 bonded metals that respond differently to heat) material connected to the indicator. As the coil heats up or cools down, the bimetallic strip coils tighter or looser, thus moving the indicator around the dial. 

The PASCO temperature sensor contains a standard 10kΩ at 25°C thermistor, a resistor whose resistance changes with its temperature. The temperature vs. resistance relationship for this particular thermistor is shown in Fig. 1:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Temp%20Resistance%20Graph%201.1a.png)

**Fig. 1: The Temperature vs. Resistance graph for this thermistor.**

_Taken from PASCO Stainless Steel Temperature Sensor Instruction Sheet [012-08060C]_

The thermistor is part of a voltage divider circuit (Fig. 2), so the readout from the sensor is a voltage. You will explore the relationship between temperature and voltage in this experiment.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Thermistor%20Circuit%20Diagram%201.1a.PNG)

**Fig. 2: A voltage divider circuit for a thermistor.**

## Materials:
* dial thermometer
* PASCO temperature sensor
* hot plate
* beaker
* LabView Analog 1Chan Graph VI
* K&H trainer board
* NI DAQ board

## Procedure:
Connect the PASCO temperature sensor (the probe with a periwinkle handle) and a 13kΩ resistor to the trainer board. Your circuit should look like the one in Figure 2. Connect channel 1 on the trainer board to the Analog Input channel 0 on the NI DAQ. Select the correct DAQ channel from the dropdown menu in the VI. Set the scale name to "Temperature (°C). Make sure you select RSE (Reference Single Ended) from the input configuration dropdown menu. Start the VI.


Fill the beaker about 1/3 of the way up with ice, and pour in a small amount of deionized water. Place it on the hot plate, but do not turn the heat on. Place the dial thermometer inside the water, and verify that it reads 0°C (add more ice and stir until it does). 

Place the PASCO sensor inside the water as well, run the VI, and record the voltage reading and the dial thermometer reading (should be 0°C) in the table (see Appendix 1 for detailed information on using the VI). At least 2" of the PASCO sensor should be submerged for accurate readings.

Turn on the hot plate, and begin heating the water up to 100°C (boiling). Record the temperature from the dial thermometer and the corresponding voltage from the PASCO sensor at a minimum of ten points (the more the better), including the readings at 0°C and 100°C. When completed, press the VI "save" button to export the data to Excel. While the water is heating, do the setup for experiments 2.1b and 2.1c. You will not be able to start data collection for experiments 2.1b and 2.1c until you are finished with the data collection for 2.1a.

Repeat the experiment to additional times.

## Analysis:
Plot your data points in MATLAB or Python (you can first save the data in an Excel file or a csv file), and fit a curve to them. You will notice that the temperature and voltage do not have a linear relationship, but rather that they will form a curve similar to the temperature vs. resistance curve (Fig. 1). The 10kΩ thermistor’s resistance (Rt) and the voltage output (Vout) are proportional. They are related by the equation

Rt = Vout*Rref/(Vin-Vout)

where Vin is the reference voltage, 5VDC, and Rref is 13kΩ. We can use the Steinhart-Hart equation to convert from resistance to temperature. The equation takes the form

T(°C) = 1/(a + b*ln(R10) + c*ln(R10)^2 + d*ln(R10)^3) – 273.15

where R10 = Rt/10,000. The coefficients provided by PASCO for this particular sensor are a = 3.35x10^-3, b = 2.56x10^-4, c = 2.38x10^-6, and d = 8.37x10^-8.