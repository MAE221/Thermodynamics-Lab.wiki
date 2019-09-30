# Lab 2.2a: PV Diagram/Heat Engine Experiment
## Background:
In this experiment, you will “build” a heat engine that can lift a mass between 100 and 200g (this could be useful for lifting an apple from the processing conveyor belt onto the packing conveyor belt). This thermal engine will have a four-stage cycle in which it undergoes both expansion and compression and performs useful mechanical work by lifting small masses from one height to another. The heat engine consists of a hollow cylinder containing a graphite piston with a diameter of 32.5mm that can move up and down with minimal friction. It is connected by tubing to the air canister, which can be alternated between the hot and cold reservoirs in order to change the pressure, and thus the volume, in the cylinder. The pressure is recorded by a Honeywell sensor identical to the one you calibrated last week that has been installed in the base of the Heat Engine Apparatus.
## Thermodynamics at Work:
As the temperature of the air trapped inside the canister, tubing, and cylinder is increased, the pressure inside the cylinder increases, which pushes up on the piston and results in an increase in volume until the pressure inside and outside the cylinder is equal. The volume in the cylinder will decrease as the air canister is moved into the cold reservoir and the trapped air cools.

## Materials:
* PASCO Heat Engine Gas Law Apparatus (Fig. 1)
* Air canister with rubber stopper and connecting tubing
* Honeywell diaphragm pressure sensor (connected to Heat Engine)
* volume (displacement) IR sensor
* K&H trainer board
* NI DAQ board
* LabView PV Diagram VI
* set of masses (100 and 200g suggested)
* bucket of hot (approx. 80°C) and cold (ice/water mix) water

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Heat%20Engine%201.1b.jpg)

**Fig. 1: The PASCO Heat Engine.**

## Procedure:
Slide the Gas Law Apparatus onto a ring stand rod and secure it at the bottom.

Connect the Gas Law Apparatus to the air canister and to the pressure sensor using the forked tubing.

Connect the pressure sensor to the National Instruments DAQ board, making note of the channel.

Slide the displacement sensor onto the ring stand rod several inches above the Gas Law Apparatus and make sure it can record the movement of the top of the piston.

Connect the displacement sensor to the DAQ board, making note of the channel.

Open the LabView VI. Under 'custom scale name' choose the correct input channels so that pressure is the y-axis (Mikes Honeywell Scale -- Dev1/ai0) and volume is the x-axis (Mikes IR Distance cal -- Dev1/ai1). Both channels should be RSE (Reference Single Ended) by default.

Place the air canister in the cold water. If the piston is at the bottom of the cylinder, disconnect one of the tubes and move the piston up until it rests around the 15-20mm mark, then reconnect the tube so that the piston remains around that position.

Click run on the VI to begin collecting data. Play around with the piston to see how the two sensors read the changes, and then clear your graph when you are ready to begin the Mass Heat Lifter experiment.

With the air canister in the cold water, gently but quickly place a mass of your choice inside the mass chamber at the top of the piston, taking care not to jostle the piston. Observe that the piston moves a few millimeters down (depending on the mass) and the graph tracks the changes in pressure and volume.

Quickly move the air canister from the cold to the hot water, and watch as the piston rises and lifts the mass.

Once the movement stops and the graph appears to remain steady, carefully remove the mass from the piston (once again taking care not to jostle it) and observe it rise a few more millimeters.

Quickly switch the air canister back into the hot water, and observe as the piston returns to a position at or near its starting point. Does the piston return to exactly the same position? Why might it not?

Stop the program and export your data.

Repeat the process until you can generate a clean PV diagram with two isobaric and two isothermal curves. Your data should resemble the sample data in Fig. 2.

Perform two more runs so that you have three total saved run for analysis. 


![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/PV%201.2a.png)

**Fig. 2: A sample PV diagram for this experiment.**

_Adapted from PASCO Heat Engine/Gas Law Apparatus Manual [013-14788A]_

