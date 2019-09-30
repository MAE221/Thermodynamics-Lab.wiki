# Lab 2.2b: Ideal Gas Law Apparatus Experiment
## Background:
In this experiment, you will use the Ideal Gas Law Syringe to take simultaneous measurements of the temperature and pressure of a gas (air) as it is compressed. The temperature is measured by a thermistor built into the base of the syringe, whose response time is approximately half a second.
## Materials:
* PASCO Ideal Gas Law Syringe (Fig. 3)
* PASCO pressure sensor
* cable with DIN connector plug on one end and receptacle on the other
* K&H trainer board with receptors for pressure sensor (DIN connector) and temperature sensor (mini stereo jack)
* NI DAQ board
* LabView Ideal Gas Law VI

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Ideal%20Gas%20Apparatus%201.1b.jpg)

**Fig. 3: The PASCO Ideal Gas Law Syringe.**

## Procedure:
Plug the DIN cable into the pressure sensor and the receptacle on the circuit board, and the temperature sensor jack into its receptor. Temperature should be RSE, but pressure should be Differential. Select the correct channels for temperature and pressure in the VI. From the drop-down under 'custom scale name' pick Mikes Thermistor cal and Mikes Jual cal. 

Set the syringe plunger to a volume of 40 cc and connect the pressure sensor to the tubing. Record this volume as V1.

Start the LabView VI, hold the base of the syringe firmly against the table, and slap the plunger all the way down as quickly as possible using the palm of your hand. Hold the plunger fully compressed until the pressure and temperature readings stabilize (less than 30 seconds).

Release the plunger, but continue collecting data until the plunger has returned to its top point (note that it may not reach 40 cc).

Repeat the experiment 2 more times.

Your data should resemble the sample data in Fig. 4.
 
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Ideal%20Gas%201.2b.png)

**Fig. 4: Sample temperature and pressure data for this experiment.**

## Analysis:
### Constant Temperature:
In your exported data, find a data point on the pressure graph at the beginning of the run before you compressed the air. Record this initial pressure as P1.

Find a data point on the pressure graph from just before you released the plunger (the temperature should have fallen back down to nearly room temperature by this point). Record this final pressure as P2.

Record the volume of the syringe when the plunger is fully compressed as V2 (this should be around 20 cc).

At constant temperature, the Ideal Gas Law reduces to P1V1 = P2V2, or

V1/V2 = P2/P1 			(1)

Using your data, calculate these ratios. Are they equal? Why not?

There is a small, consistent error in your data that you can account for: the volume calibration of the syringe does not include the volume of air in the tubing that connects it to the pressure sensor. If we call this unknown volume V0, we can rewrite equation (1) more correctly as

(V1+V0)/(V2+V0) = P2/P1		(2)

Using your data, algebraically solve for the volume V0.

### Varying Temperature:
Select a data point (this can be the same as the one you used previously, or not) on the temperature graph from before you compressed the air. Record this initial temperature as T1, and record the corresponding initial pressure at that time as P1.

Record the initial volume V1, including your calculated value of V0 (V1 should not equal 40 cc).

Select the data point at which the temperature (not the pressure) peaks. Record this temperature as T2, and the corresponding pressure as P2.

Record the volume of the fully compressed plunger, including V0, as V2.

From the Ideal Gas Law, we see that

PV/T = Constant.

Use your values to calculate the ratios

P1V1/T1

and

P2V2/T2

Compare the two ratios. Are they about the same? Calculate the percent difference between them using

Percent Difference = (Value 2 – Value 1)/Value 1 * 100

## Questions:
When you compress the syringe, suddenly cutting its volume in half, the pressure inside the syringe changes by more than a factor of 2. Why does this momentary spike occur?

When you compress the syringe, both the temperature and the pressure go up. After a short time, the temperature returns to room temperature, but the pressure remains at a higher value than before. Why?

When the plunger is released, what happens to the temperature? Why?

_Adapted from PASCO Ideal Gas Law Apparatus Manual [012-08420A]_
