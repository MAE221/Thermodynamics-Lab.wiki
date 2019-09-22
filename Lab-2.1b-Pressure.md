# Lab 2.1b: Pressure
## Background:
The Honeywell pressure sensor (small black chip) contains a flexible membrane (diaphragm) that seals in a fluid of known pressure. As the pressure outside the sensor changes, it pushes against the diaphragm, which is attached to an electrical resistor (strain gauge). The resistance changes as it is stretched, thus changing the current running through it, which allows the chip to measure the change in pressure as a voltage. Since it is a differential (rather than absolute) pressure sensor, it measures the gauge pressure (i.e., the pressure difference between the outside air and the air in the tubing). This sensor is designed to detect pressure changes up to 5 PSI (~34.5 kPa), so it will be used to detect the small changes in pressure inside the PASCO Heat Engine.

## Materials:
* Honeywell pressure sensor [model 001PDAA3]
* Jual pressure sensor [model MPX5700AP (operating pressure 2.18 – 101.5 PSI)] [Do we use this at all during the lab?]
* PASCO Heat Engine (Fig. 3)
* set of masses (~20g increments)
* PASCO Ideal Gas Law Syringe (Fig. 4)
* LabView Analog 1Chan Graph VI
* DIN receptacle to DIN plug cable
* K&H trainer board
* NI DAQ board

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Heat%20Engine%201.1b.jpg)

**Fig. 3: The PASCO Heat Engine.**

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Ideal%20Gas%20Apparatus%201.1b.jpg)

**Fig. 4: The PASCO Ideal Gas Law Syringe.**

## Procedure (Honeywell Sensor):
Set the piston of the Heat Engine at a height of about 30mm. Using the tubing connected to the metal canister/volume, connect the Heat Engine to the Honeywell pressure sensor. Make sure the channel to which the pressure sensor is connected matches the channel selected in the VI. From the input configuration dropdown menu select RSE. The scale should be "Mass (g)." 

Start the VI and make note of the starting voltage. Gently place a mass on top of the piston. The piston should lower slightly. Record the total mass placed on top and the voltage readout from the VI. Keep adding masses and recording total mass and the voltage readout in your table, until you have 5 data points.

Repeat the experiment two more times.

## Analysis (Honeywell Sensor):
The diameter of the piston is 32.5mm. Use this to calculate the cross-sectional area (A) of the cylinder.

Calculate the force pushing down on the piston at each data point due to the added mass using F = mg (where g = ~9.8m/s) and record it in your table next to its corresponding mass and voltage.

Subtract the initial voltage (from before any masses were placed on the piston) from each recorded voltage. You now have the change in voltage resulting from increasing the force.

Use the equation P = F/A to calculate the gauge pressure (P) inside the piston at each point. NOTE: gauge pressure refers to the additional pressure, which is why you did not account for the mass of the air column above the piston also pushing down on it. In this experiment, you are calculating the difference between the outside pressure (atmospheric pressure) and the pressure after adding a mass.

Your pressure will be in N/mm^2. 1 N/mm^2 is equivalent to 1 MPa. Convert your values to kPa.

In MATLAB or Python, make a plot of the calculated pressure vs. the recorded voltage, and fit a line to it to show you the relationship between the voltage and gauge pressure. The relationship should be linear. Record the equation of the trendline, as you will need it to convert from voltage to pressure in next week's lab.

## Procedure (PASCO Sensor):
Set the PASCO Ideal Gas Law Syringe to a volume of 60ml and connect it to the PASCO [Why was this changed from the Jual pressure sensor?] pressure sensor. You can leave the temperature probe (mini stereo jack) unplugged. Use the DIN to DIN cable to connect the pressure sensor to the receptacle in the trainer board.

Select the appropriate channel to which the pressure sensor is wired in the VI. Make sure you select Differential from the input configuration dropdown menu. Start the VI.  [Hi. It looks like this procedure changed.  Why?]

Hold the base of the syringe steady and push the plunger down until it bottoms out to 20ml. Hold it until you see the voltage flatten out, then let go and export your data (make note of the starting volume).

Repeat this procedure starting at 50ml and 40ml. Also disconnect the syringe completely, and record a short run where the pressure sensor is only exposed to the atmosphere. You will notice that the voltage at atmospheric pressure is slightly less than the voltage when the plunger is simply at rest--what might cause this discrepancy?

## Analysis (PASCO Sensor):
In your data for starting volumes of 40, 50, and 60ml, identify a point at which the pressure has stabilized after the compression, and record the voltage. Also record the stable voltage at atmospheric pressure (when the sensor is left open to the air).

By the Ideal Gas Law, it is clear that if you reduce the volume of a gas by a factor of _k_ and hold everything but pressure constant, the pressure will increase by that same factor of _k_. To calculate _k_ for each run, take the ratio of the starting volume to the final volume (20ml). If we assume that the initial pressure in the syringe before depressing the plunger was 1 atm, the _k_ factor gives you the pressure (in atm) after each compression.

Plot the voltage of the final pressure against the _k_ of each run, and fit a line to it using MATLAB. Just like the Honeywell sensor, you should observe a linear relationship. In fact, the PASCO sensor is calibrated so that a pressure of 1 atm (~101 kPa) corresponds to 1V of pressure. This means that your value of _k_ should be very close to the voltage output of the pressure sensor. Is it?

You will notice a slight discrepancy. This is due in part to the extra volume of air contained in the tubing connecting the Syringe to the pressure sensor, which means that your calculated _k_ values are slightly off. We will explore this extra volume more next week.