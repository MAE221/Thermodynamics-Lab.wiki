# Objectives:
1) Explore the specific heat formula: Q = mC∆T
2) Calculate the specific heat of water
# Lab 2.2a: Calorimeter Experiment
## Background:
The PASCO Calorimeter consists of two aluminum containers, and insulating container and cap, and an insulated resistor mounted on the cap. When a current is run through the resistor, it heats up and thus begins to heat up the inner chamber and whatever is inside it. The spacer maintains an insulating cushion of air between the inner and outer chambers, so that almost all of the heat dissipated in the resistor is used to heat up the item of interest, rather than "escaping" out of the system and into the surrounding air.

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

Turn off the power supply. The resistor will be hot--be careful if you decide to open up the calorimeter.

Repeat the experiment a few more times.

## Analysis:
To calculate the specific heat of water, you need to plug values into the specific heat formula.

You have recorded the mass of the water and the mass of the aluminum container. By subtracting the final recorded temperature from the initial in your data, you can calculate the ∆T you will use. The specific heat of aluminum is 0.9 J/(g°C), so the only remaining unknown value is Q.

In this circuit, nearly all of the energy provided by the power supply is dissipated in the resistor that heats the water (a negligible amount is dissipated in the wiring). Since the current is constant and the voltage remains more or less constant throughout the experiment, you can use the equation P = IV to calculate the power going into the resistor at any given moment, and use the length of time for which the experiment was running to find the total energy delivered and then dissipated as heat in the resistor.

Now that you have all the parameters, you can solve for the specific heat (C) of water. Don't forget that the dissipated energy did not heat up only the water, but also the aluminum inner container--you will have to incorporate this into your equation.

# Lab 2.2b: Pressure Cooker Experiment

# Lab 2.2c: Indium Experiment