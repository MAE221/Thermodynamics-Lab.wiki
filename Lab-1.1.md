# Objectives:
1)	Learn to use and explore the differences between “old-fashioned” and digital temperature, pressure, and displacement (used to calculate volume) sensors
2)	Calibrate these sensors
3)	Learn to capture and plot data, fit a curve using at least 4 data points
# Lab 1.1a: Temperature
## Background:
Dial thermometers contain a coil of bimetallic (made from 2 bonded metals that respond differently to heat) material connected to the indicator. As the coil heats up or cools down, the bimetallic strip coils tighter or looser, thus moving the indicator around the dial. The PASCO temperature sensor contains a standard 10kΩ at 25°C thermistor, a resistor whose resistance changes with its temperature. The temperature vs. resistance relationship for this particular thermistor is shown in Fig. 1:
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
Connect the PASCO temperature sensor to the receptor on the trainer board. Select the correct channel from the dropdown menu in the VI. The temperature sensor should be RSE (Reference Single Ended).


Fill the beaker about 1/3 of the way up with ice, and pour in a small amount of water. Place it on the hot plate, but do not turn the heat on. Place the dial thermometer inside the water, and verify that it reads 0°C (add more ice and stir until it does). 

Place the PASCO sensor inside the water as well, run the VI, and record the voltage reading and the dial thermometer reading (should be 0°C) in a table.

Turn on the hot plate, and begin heating the water up to 100°C (boiling). Record the temperature from the dial thermometer and the corresponding voltage from the PASCO sensor at a minimum of two more points (the more the better) between 0 and 100°C, and then record the readings at 100°C.

Repeat the experiment at least twice more.

## Analysis:
Plot your data points in MATLAB or Excel, and fit a curve to them. You will notice that the temperature and voltage do not have a linear relationship, but rather that they will form a curve similar to the temperature vs. resistance curve (Fig. 1). This is because the 10kΩ thermistor’s resistance (Rt) and the voltage output (Vout) are proportional. They are related by the equation

Rt = Vout*Rref/(Vin-Vout)

where Vin is the reference voltage, 10VDC, and Rref is 13kΩ. We can use the Steinhart-Hart equation to convert from resistance to temperature. The equation takes the form

T(°C) = 1/(a + b*ln(R10) + c*ln(R10)^2 + d*ln(R10)^3) – 273.15

with R10 = Rt/10,000, and the coefficients provided by PASCO for this particular sensor are a = 3.35x10^-3, b = 2.56x10^-4, c = 2.38x10^-6, and d = 8.37x10^-8.

# Lab 1.1b: Pressure
## Background:
The Honeywell pressure sensor (small black chip) contains a flexible membrane (diaphragm) that seals in a fluid of known pressure. As the pressure outside the sensor changes, it pushes against the diaphragm, which is attached to an electrical resistor (strain gauge). The resistance changes as it is stretched, thus changing the current running through it, which allows the chip to measure the change in pressure as a voltage. Since it is a differential (rather than absolute) pressure sensor, it measures the gauge pressure (i.e., the pressure difference between the outside air and the air in the tubing). This sensor is designed to detect pressure changes up to 5 PSI (~34.5 kPa), so it will be used to detect the small changes in pressure inside the Heat Engine.

The PASCO Sensor also contains a diaphragm and a strain gauge, but this sensor measures absolute pressure as opposed to gauge pressure, meaning that it will measure atmospheric pressure as ~14.7 PSI rather than 0 PSI. This sensor detects up to about 101.5 PSI (700 kPa), so we will use it with the pressure cooker (and later with the PASCO Idea Gas Law Syringe, which reaches much higher pressures than the Heat Engine Apparatus).

## Materials:
-Honeywell pressure sensor

-PASCO pressure sensor

-PASCO Heat Engine (Fig. 3)

-set of masses (~20g increments)

-PASCO Ideal Gas Law Syringe (Fig. 4)

-LabView Analog 1Chan Graph VI

-DIN receptacle to DIN plug cable

-pre-wired trainer board

-NI DAQ board

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Heat%20Engine%201.1b.jpg)

**Fig. 3: The PASCO Heat Engine.**

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Ideal%20Gas%20Apparatus%201.1b.jpg)

**Fig. 4: The PASCO Ideal Gas Law Syringe.**

## Procedure (Honeywell Sensor):
Connect the Heat Engine to the Honeywell pressure sensor, and make sure the channel to which the pressure sensor is connected matches the channel selected in the VI. This sensor should be RSE.

Set the piston at a height of about 30mm, then close the stopcock on the end of the tubing not connected to the pressure sensor to seal in the air. Start the VI and make note of the starting voltage.

Gently place a mass on top of the piston. The piston should lower slightly. Record the total mass placed on top and the voltage readout from the VI.

Keep adding masses and recording total mass and the voltage readout in your table, until you have at least 5 data points.

Repeat the experiment 2-3 more times.

## Analysis (Honeywell Sensor):
The diameter of the piston is 32.5mm. Use this to calculate the cross-sectional area (A) of the cylinder.

Calculate the force pushing down on the piston at each data point due to the added mass using F = mg (where g = ~9.8m/s) and record it in your table next to its corresponding mass and voltage.

Subtract the initial voltage (from before any masses were placed on the piston) from each recorded voltage. You now have the change in voltage resulting from increasing the force.

Use the equation P = F/A to calculate the gauge pressure (P) inside the piston at each point. NOTE: gauge pressure refers to the additional pressure, which is why you did not account for the mass of the air column above the piston also pushing down on it. In this experiment, you are calculating the difference between the outside pressure (atmospheric pressure) and the pressure after adding a mass.

Your pressure will be in N/mm^2. 1 N/mm^2 is equivalent to 1 MPa. Convert your values to kPa.

In MATLAB or Excel, make a plot of the calculated pressure vs. the recorded voltage, and fit a line to it to show you the relationship between the voltage and gauge pressure. The relationship should be linear. Record the equation of the trendline, as you will need it to convert from voltage to pressure in next week's lab.

## Procedure (PASCO Sensor):
Set the PASCO Ideal Gas Law Syringe to a volume of 60ml and connect it to the PASCO pressure sensor. You can leave the temperature probe (mini stereo jack) unplugged.

Use the DIN to DIN cable to connect the pressure sensor to the receptacle in the trainer board.

Select the appropriate channel to which the pressure sensor is wired in the VI. Make sure you select Differential from the input configuration dropdown menu. Start the VI.

Hold the base of the Syringe steady and push the plunger down until it bottoms out to 20ml. Hold it until you see the voltage flatten out, then let go and export your data to Excel or MATLAB (make note of the starting volume).

Repeat this procedure starting at 50ml and 40ml. Also disconnect the Syringe completely, and record a short run where the pressure sensor is only exposed to the atmosphere. You will notice that the voltage at atmospheric pressure is slightly less than the voltage when the plunger is simply at rest--what might cause this discrepancy?

## Analysis (PASCO Sensor):
In your data for starting volumes of 40, 50, and 60ml, identify a point at which the pressure has stabilized after the compression, and record the voltage. Also record the stable voltage at atmospheric pressure (when the sensor is left open to the air).

By the Ideal Gas Law, it is clear that if you reduce the volume of a gas by a factor of _k_ and hold everything but pressure constant, the pressure will increase by that same factor of _k_. To calculate _k_ for each run, take the ratio of the starting volume to the final volume (20ml). If we assume that the initial pressure in the syringe before depressing the plunger was 1 atm, the _k_ factor gives you the pressure (in atm) after each compression.

Plot the voltage of the final pressure against the _k_ of each run, and fit a line to it.

Just like the Honeywell sensor, you should observe a linear relationship. In fact, the PASCO sensor is calibrated so that a pressure of 1 atm (~101 kPa) corresponds to 1V of pressure. This means that your value of _k_ should be very close to the voltage output of the pressure sensor. Is it?

You will notice a slight discrepancy. This is due in part to the extra volume of air contained in the tubing connecting the Syringe to the pressure sensor, which means that your calculated _k_ values are slightly off. We will explore this extra volume more next week.

# Lab 1.1c: Displacement
## Background:
The Infrared distance sensor emits an IR beam and then detects the angle at which the light is reflected back to it. The changes in angle allow the sensor to calculate how far away the object is. This IR sensor detects the distance of objects moving between 2 and 15cm of the sensor. The heat engine cylinder has graduations along the side to show the height of the piston relative to the base of the cylinder, and the piston can be displaced up to 8.5cm.

## Materials:
-Sharp IR distance sensor, 2-15cm

-PASCO Heat Engine Apparatus and air canister (Fig. 3)

-pre-wired trainer board

-NI DAQ board

-hot plate

-beaker

-LabView Analog 1Chan Graph VI

## Procedure:
Fill the beaker about 1/3 of the way up with water, and set it on the hot plate. Do not turn the hot plate on.

Slide the heat engine onto the ring stand and secure it at the base.

Place the air canister in the water. Line up the piston in the heat engine so that it reads 0mm.

Connect the Heat Engine to the air canister, and close off the other end of the tubing with the stopcock.

Use binder clips to connect the IR sensor to the bottom of a ring stand clamp, then slide the clamp onto the ring stand and secure it so that the IR sensor is 12cm above the platform at the top of the cylinder.

As above, make sure the VI has the correct channels selected and is reading RSE.

Start the VI.

Record the reading on the cylinder (should be 0) and the reading on the digital display of the VI. Turn on the hot plate. As the air trapped in the canister, tubing, and cylinder heats up, it will expand and cause the piston to rise.

Record at least 4 more data points (reading from cylinder graduations and IR sensor) as the water continues to heat up and the piston rises.

Repeat the experiment 2-3 more times.
## Analysis:
Plot your data on a voltage (IR sensor) vs. distance (cylinder readings) graph in Excel or MATLAB and find a best-fit line to show the relationship between the two. This will allow you to calibrate your IR sensor.