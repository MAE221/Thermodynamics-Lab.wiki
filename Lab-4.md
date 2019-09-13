# Objectives:
1)	Develop an understanding of the practical implications of the ideal gas law
2)	Continue to increase familiarity with pressure, temperature, and volume (displacement) sensors
3)	See how thermodynamic work can be used to perform useful mechanical work

# Lab 1.2a: PV Diagram/Heat Engine Experiment
## Background:
In this experiment, you will “build” a heat engine that can lift a mass between 100 and 200g (this could be useful for lifting an apple from the processing conveyor belt onto the packing conveyor belt). This thermal engine will have a four-stage cycle in which it undergoes both expansion and compression and performs useful mechanical work by lifting small masses from one height to another. The heat engine consists of a hollow cylinder containing a graphite piston with a diameter of 32.5mm that can move up and down with minimal friction. It is connected by tubing to the air canister, which can be alternated between the hot and cold reservoirs in order to change the pressure, and thus the volume, in the cylinder. The pressure is recorded by a Honeywell sensor identical to the one you calibrated last week that has been installed in the base of the Heat Engine Apparatus.
## Thermodynamics at Work:
As the temperature of the air trapped inside the canister, tubing, and cylinder is increased, the pressure inside the cylinder increases, which pushes up on the piston and results in an increase in volume until the pressure inside and outside the cylinder is equal. The volume in the cylinder will decrease as the air canister is moved into the cold reservoir and the trapped air cools.

## Materials:
-PASCO Heat Engine Gas Law Apparatus (Fig. 1)

-Air canister with rubber stopper and connecting tubing

-Honeywell diaphragm pressure sensor (connected to Heat Engine)

-volume (displacement) IR sensor

-pre-wired trainer board

-NI DAQ board

-LabView PV Diagram VI

-set of masses (100 and 200g suggested)

-bucket of hot (approx. 80°C) and cold (ice/water mix) water

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Heat%20Engine%201.1b.jpg)

**Fig. 1: The PASCO Heat Engine.**

## Procedure:
Slide the Gas Law Apparatus onto a ring stand rod and secure it at the bottom.

Connect the Gas Law Apparatus to the air canister and to the pressure sensor using the forked tubing.

Connect the pressure sensor to the National Instruments DAQ board, making note of the channel.

Slide the displacement sensor onto the ring stand rod several inches above the Gas Law Apparatus and make sure it can record the movement of the top of the piston.

Connect the displacement sensor to the DAQ board, making note of the channel.

Open the LabView VI and choose the correct input channels so that pressure is the y-axis and volume is the x-axis. Both channels should be RSE (Reference Single Ended).

Place the air canister in the cold water. If the piston is at the bottom of the cylinder, disconnect one of the tubes and move the piston up until it rests around the 15-20mm mark, then reconnect the tube so that the piston remains around that position.

Click run on the VI to begin collecting data. Play around with the piston to see how the two sensors read the changes, and then clear your graph when you are ready to begin the Mass Heat Lifter experiment.

With the air canister in the cold water, gently but quickly place a mass of your choice inside the mass chamber at the top of the piston, taking care not to jostle the piston. Observe that the piston moves a few millimeters down (depending on the mass) and the graph tracks the changes in pressure and volume.

Quickly move the air canister from the cold to the hot water, and watch as the piston rises and lifts the mass.

Once the movement stops and the graph appears to remain steady, carefully remove the mass from the piston (once again taking care not to jostle it) and observe it rise a few more millimeters.

Quickly switch the air canister back into the hot water, and observe as the piston returns to a position at or near its starting point. Does the piston return to exactly the same position? Why might it not?

Stop the program and export your data.

Repeat the process until you can generate a clean PV diagram with two isobaric and two isothermal curves. Your data should resemble the sample data in Fig. 2.

Perform a few more runs so that you have 4 total saved run for analysis. 


![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/PV%201.2a.png)

**Fig. 2: A sample PV diagram for this experiment.**

_Adapted from PASCO Heat Engine/Gas Law Apparatus Manual [013-14788A]_

# Lab 1.2b: Ideal Gas Law Apparatus Experiment
## Background:
In this experiment, you will use the Ideal Gas Law Syringe to take simultaneous measurements of the temperature and pressure of a gas (air) as it is compressed. The temperature is measured by a thermistor built into the base of the syringe, whose response time is approximately half a second.
## Materials:
-PASCO Ideal Gas Law Syringe (Fig. 3)

-PASCO pressure sensor

-cable with DIN connector plug on one end and receptacle on the other

-pre-wired trainer board with receptors for pressure sensor (DIN connector) and temperature sensor (mini stereo jack)
-NI DAQ board

-LabView Ideal Gas Law VI

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Ideal%20Gas%20Apparatus%201.1b.jpg)

**Fig. 3: The PASCO Ideal Gas Law Syringe.**

## Procedure:
Plug the DIN cable into the pressure sensor and the receptacle on the circuit board, and the temperature sensor jack into its receptor. Select the correct channels for temperature and pressure in the VI. Temperature should be RSE, but pressure should be Differential.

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
