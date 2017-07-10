# Objectives:
# Lab 2.2a: Calorimeter Experiment
## Background:
## Materials: 
-PASCO Energy Transfer Calorimeter (Fig. 1)

-de-ionized water (~40g)

-scale

-pre-wired trainer board

-power supply

-NI DAQ board

-LabView Calorimeter VI

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Calorimeter%202.2a.jpg)

**Fig. 1: The PASCO Calorimeter.**

## Procedure: 
Remove the inner chamber of the calorimeter and use the scale to record its mass. Tare the scale.

Fill the chamber about 2/3 of the way up with DI water, and make sure to wipe off any droplets on the outside of the chamber.

Use the scale to record the mass of the water you added.

Place the inner chamber back into the outer chamber, ensuring that the spacer is placed inside.

Plug the two calorimeter leads into the power supply and place the cover (with the resistor passing through) onto the calorimeter. Pass the PASCO temperature sensor (thermistor) through the second hole in the cover.

Connect the temperature sensor to the receptacle in the trainer board. Connect a lead from the two calorimeter leds to the DAQ board. Make sure the correct channels are selected in the VI (both inputs should be RSE).

Turn on the power supply and flick the switch on the display to the "AMPS" setting to show current. Set the current to 0.75A, and then switch the display to read the voltage. The "C.C." (constant current) LED on the power supply should be turned on. Start the VI.

The thermistor should read ~25°C (room temperature). Record data until the temperature reaches 35-40°C, then stop the VI and export your data.

## Analysis:

