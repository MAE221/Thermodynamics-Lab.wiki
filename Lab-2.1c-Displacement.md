# Lab 2.1c: Displacement
## Background:
The Infrared distance sensor emits an IR beam and then detects the angle at which the light is reflected back to it. The changes in angle allow the sensor to calculate how far away the object is. This IR sensor detects the distance of objects moving between 4 and 30cm of the sensor. The heat engine cylinder has graduations along the side to show the height of the piston relative to the base of the cylinder, and the piston can be displaced up to 7.5cm.

## Materials:
* Sharp IR distance sensor, 7-30cm
* PASCO Heat Engine Apparatus (Fig. 3)
* K&H trainer board
* NI DAQ board
* LabView Analog 1Chan Graph VI

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/SHARP_IRsensor_curve.png)

**Fig. 5: The output voltage vs. distance to object for the SHARP IR distance sensor.**

## Procedure:

The heat engine has been mounted onto the ring stand and secured at the base for you. The pressure port should be open to the air.  The IR sensor should also have been mounted onto the ring stand for you.  Make sure that it is 18cm above the platform at the top of the cylinder. 

Make sure the VI has the correct channels selected and is reading RSE. Set the scale to "Displacement (mm)." [Where did the lowpass button go? Nan?] Start the VI.

Starting at 0mm, manually move the piston upwards and lock it in place using the screw at the top and then record the displacement (written on the side of the cylinder) and the voltage reading from the distance sensor. Collect 5 data points.

## Analysis:
Plot your data on a voltage (IR sensor) vs. distance (cylinder readings) graph in MATLAB or Python and find a best-fit line to show the relationship between the two. This will allow you to calibrate your IR sensor.