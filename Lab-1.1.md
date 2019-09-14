# Objectives
Use a thermocouple to measure temperature

# Lab 1.1: Thermocouple
## Background:
A thermocouple is a temperature measurement sensor consisting of two dissimilar metals joined together at one end (junction) that produces a small thermoelectric voltage. A change in that voltage is interpreted as a change in temperature. The thermocouple is not a linear sensor, but instead a Direct Polynomial is used when converting μV to °C and Inverse Polynomial converting °C to μV. 

There are many types of thermocouples, all with different (though sometimes overlapping) temperature ranges. For the exercises that follow, we will be using Type T thermocouple: copper for one wire, and constantan, a copper nickel alloy, for the second wire. The voltage vs. temperature curve for a Type T thermocouple is shown in Fig. 1.

Since any junction between dissimilar materials will create a voltage, care must be taken in attaching the thermocouple to the voltmeter to measure voltage. When each wire is attached to one of the voltmeter terminals, a new thermoelectric voltage is created. If the two wires attached to the terminals are of different materials, these voltages are different and depend on the temperature at the terminals. Since we now have three competing junctions, each with its own voltage, it is impossible to say what the voltage (and therefore temperature) is of the original thermocouple junction. 

This situation can be remedied in one of two ways. An electronic compensator can be purchased which is designed to output a compensating voltage to cancel out the spurious terminal voltages. These circuits are used in commercial temperature transmitters. A simpler, though less convenient method, however, is to introduce yet another junction at a known temperature, as is shown in Fig. 5. Both leads to the terminals are now of the same material, so that the thermoelectric voltages created at the voltmeter terminals cancel. The voltmeter now reads the difference between the voltages of the two remaining junctions which we will call the active and reference junctions. If the reference junction is then held at a constant, known temperature, the temperature of the active junction can be determined. The most convenient temperature is 0°C, which is easily achieved using an ice bath. This technique is known as Cold Junction Compensation (CJC).

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Thermocouple%20Curve%202.1b.gif)

**Fig. 1: The voltage vs. temperature curve for a Type T thermocouple.**

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CJC%202.1b.PNG)

**Fig. 2: A thermocouple setup with Cold Junction Compensation.**


## Materials:
-thermocouple

-ice bath in thermos

-NI DAQ board

-LabView Thermocouple VI

-beaker

-hot plate

-dial thermometer

-multimeter

## Procedure:

Fill the beaker about halfway up with water and place it on the hot plate.

Put both the thermocouple (one end) and the dial thermometer into the water.

Put the second end of the thermocouple inside the ice bath.

Plug the thermocouple into the DAQ board and select the correct channel in the LabView. Also plug the thermocouple into the multimeter.

Turn on the hot plate and start the LabView. As the water heats up, **record the reading on the dial thermometer (°C) and from the thermocouple (Volts on the multimeter and °C on the LabView)**. **Take around 10 data points as the water continues to heat up**.

Usually three trials are needed to estimate the errors. **For this time we do not need to repeat the experiments**.

**Please see the details for the experiments in [walkthrough](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.1-walkthrough).**

## Analysis:
Plot your data points and fit a line to them. This will allow you to see the temperature/voltage correspondence of a type T thermocouple. This should be similar to the curve shown in Fig. 1.