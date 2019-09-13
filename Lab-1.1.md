# Objectives
1) Understand and build Wheatstone bridges

2) Use strain gauges to measure the deformation of a beam under load

3) Use a thermocouple to measure temperature

# Lab 2.1a: Strain Gauge
## Background:
A strain gauge is an instrument used to measure the static deformation of a material. It consists of a grid of thin wire deposited on a thin flexible insulating backing. The backing is stuck onto a material (e.g., a metal beam), so that as the beam deforms, the grid deforms with it. The deformation results in a change in resistance in the wire, since its length and cross-sectional area will change as it is stretched or compressed. This change in resistance can then be measured using a voltage divider. The changes in resistance are extremely small.

The pattern of the grid means that while the gauge is sensitive to strain in the direction that the wires run, it is fairly insensitive to lateral strain across the gauge. Typical gauge resistances (unstrained) are 120, 350, 600 or 700 ohms. A magnified strain gauge is shown in Fig. 1, and the configuration we will be using is shown in Fig. 2.

![](https://ueidaq.files.wordpress.com/2013/08/strain-gauge-figure1.jpg)

**Fig. 1: A magnified strain gauge.**

![](http://www.ni.com/cms/images/devzone/tut/full_bridge_1.gif)

**Fig. 2: The strain gauge configuration on the steel beam.**

_Taken from National Instruments_

**INSERT BACKGROUND INFO ABOUT WHEATSTONE BRIDGES**

Fig. 3 shows a Wheatstone bridge circuit diagram. This is how the four strain gauges need to be set up.

![](http://www.ni.com/cms/images/devzone/tut/wheatstone2.png)

**Fig. 3: A Wheatstone bridge.**

_Taken from National Instruments_


**INSERT Vout EQUATION lamyaa **

You will see from the equation that if the resistance of the strain gauge were to change from, say, 350 Ohms to 349 Ohms, it would only make a very small difference in the voltage output. As a result, we need to amplify the signal in order to see significant voltage changes. We could use an external amplifier, but the DAQ board we are using has a built-in amplifier that is activated for strain gauges.

## Materials:
-4 strain gauges mounted to a steel beam

-power supply

-NI DAQ board

-set of hanging masses


## Procedure:
Take a strain gauge and ensure that it is wired correctly, using the Wheatstone bridge for reference. It should be connected to both the power supply (5V) and the DAQ board.

Clamp the strain gauge to the table. Make sure that it is clamped all the way up to the table's edge, so that the pivot point is right along the corner of the table.

Begin recording data. Hang masses from the hole in the steel beam and record the total mass and the change in output voltage from the strain gauge.

# Lab 2.1b: Thermocouple
## Background:
A thermocouple is a temperature measurement sensor consisting of two dissimilar metals joined together at one end (junction) that produces a small thermoelectric voltage. A change in that voltage is interpreted as a change in temperature. The thermocouple is not a linear sensor, but instead a Direct Polynomial is used when converting μV to °C and Inverse Polynomial converting °C to μV. 

There are many types of thermocouples, all with different (though sometimes overlapping) temperature ranges. For the exercises that follow, we will be using Type T thermocouple: copper for one wire, and constantan, a copper nickel alloy, for the second wire. The voltage vs. temperature curve for a Type T thermocouple is shown in Fig. 4.

Since any junction between dissimilar materials will create a voltage, care must be taken in attaching the thermocouple to the voltmeter to measure voltage. When each wire is attached to one of the voltmeter terminals, a new thermoelectric voltage is created. If the two wires attached to the terminals are of different materials, these voltages are different and depend on the temperature at the terminals. Since we now have three competing junctions, each with its own voltage, it is impossible to say what the voltage (and therefore temperature) is of the original thermocouple junction. 

This situation can be remedied in one of two ways. An electronic compensator can be purchased which is designed to output a compensating voltage to cancel out the spurious terminal voltages. These circuits are used in commercial temperature transmitters. A simpler, though less convenient method, however, is to introduce yet another junction at a known temperature, as is shown in Fig. 5. Both leads to the terminals are now of the same material, so that the thermoelectric voltages created at the voltmeter terminals cancel. The voltmeter now reads the difference between the voltages of the two remaining junctions which we will call the active and reference junctions. If the reference junction is then held at a constant, known temperature, the temperature of the active junction can be determined. The most convenient temperature is 0°C, which is easily achieved using an ice bath. This technique is known as Cold Junction Compensation (CJC).

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Thermocouple%20Curve%202.1b.gif)

**Fig. 4: The voltage vs. temperature curve for a Type T thermocouple.**

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CJC%202.1b.PNG)

**Fig. 5: A thermocouple setup with Cold Junction Compensation.**


## Materials:
-thermocouple

-ice bath in thermos

-NI DAQ board

-LabView Thermocouple VI

-beaker

-hot plate

-dial thermometer

## Procedure:

Fill the beaker about halfway up with water and place it on the hot plate.

Put both the thermocouple (one end) and the dial thermometer into the water.

Put the second end of the thermocouple inside the ice bath.

Plug the thermocouple into the DAQ board and select the correct channel in the VI. Make sure the CJC is set to 0,

Turn on the hot plate and start the VI. As the water heats up, record the reading on the dial thermometer (°C) and from the thermocouple (Volts). Take several data points as the water continues to heat up.

## Analysis:
Plot your data points and fit a line to them. This will allow you to see the temperature/voltage correspondence of a type T thermocouple. This should be similar to the curve shown in Fig. 4.