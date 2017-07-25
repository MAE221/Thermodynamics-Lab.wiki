# Objectives
1) Understand and build Wheatstone bridges
2) Use strain gauges to measure the deformation of a beam under load
3) Use a thermocouple to measure temperature
4) Use a common Instrumentation Amplifier to collect data
# Lab 2.1a: Strain Gauge
## Background:
A strain gauge is an instrument used to measure the static deformation of a material. It consists of a grid of thin wire deposited on a thin flexible insulating backing. The backing is stuck onto a material (e.g., a metal beam), so that as the beam deforms, the grid deforms with it. The deformation results in a change in resistance in the wire, since its length and cross-sectional area will change as it is stretched or compressed. This change in resistance can then be measured using a voltage divider.
Typical gauge resistances (unstrained) are 120, 350, 600 or 700 ohms. A magnified strain gauge is shown in Fig. 1.

![](https://ueidaq.files.wordpress.com/2013/08/strain-gauge-figure1.jpg)

**Fig. 1: A magnified strain gauge.**

**INSERT BACKGROUND INFO ABOUT WHEATSTONE BRIDGES**

## Materials:
## Procedure:
# Lab 2.1b: Thermocouple
## Background:
A thermocouple is a temperature measurement sensor consisting of two dissimilar metals joined together at one end (junction) that produces a small thermoelectric voltage. A change in that voltage is interpreted as a change in temperature. The thermocouple is not a linear sensor, but instead a Direct Polynomial is used when converting μV to °C and Inverse Polynomial converting °C to μV. 

There are many types of thermocouples, all with different (though sometimes overlapping) temperature ranges. For the exercises that follow, we will be using Type T thermocouple: copper for one wire, and constantan, a copper nickel alloy, for the second wire. 

Since any junction between dissimilar materials will create a voltage, care must be taken in attaching the thermocouple to the voltmeter to measure voltage. When each wire is attached to one of the voltmeter terminals, a new thermoelectric voltage is created. If the two wires attached to the terminals are of different materials, these voltages are different and depend on the temperature at the terminals. Since we now have three competing junctions, each with its own voltage, it is impossible to say what the voltage (and therefore temperature) is of the original thermocouple junction. 

This situation can be remedied in one of two ways. An electronic compensator can be purchased which is designed to output a compensating voltage to cancel out the spurious terminal voltages. These circuits are used in commercial temperature transmitters. A simpler, though less convenient method, however, is to introduce yet another junction at a known temperature, as is shown in Fig. 2. Both leads to the terminals are now of the same material, so that the thermoelectric voltages created at the voltmeter terminals cancel. The voltmeter now reads the difference between the voltages of the two remaining junctions which we will call the active and reference junctions. If the reference junction is then held at a constant, known temperature, the temperature of the active junction can be determined. The most convenient temperature is 0°C, which is easily achieved using an ice bath. This technique is known as Cold Junction Compensation (CJC).

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CJC%202.1b.PNG)

**Fig. 2: A thermocouple setup with Cold Junction Compensation.**

## Materials:
## Procedure: