# Objectives:
1) Explore the specific heat formula: Q = mC∆T
2) Calculate the specific heat of water
# Lab 2.2a: Calorimeter Experiment
## Background:
The calorimeter consists of two styrofoam cups, a cardboard cap, and an insulated resistor mounted on the cap. When a current is run through the resistor, it heats up and thus begins to heat up the inner chamber and whatever is inside it. There is an insulating cushion of air between the inner and outer cups, so that almost all of the heat dissipated in the resistor is used to heat up the item of interest, rather than "escaping" out of the system and into the surrounding air.

## Materials: 
-two stacked styrofoam cups

-cold de-ionized water (~40g)

-scale

-pre-wired trainer board

-power supply

-NI DAQ board

-LabView Calorimeter VI


## Procedure: 
Remove the inner cup from the calorimeter and use the scale to record its mass. Tare the scale.

Fill the cup about 2/3 of the way up with DI water, and make sure to wipe off any droplets on the outside of the chamber.

Use the scale to record the mass of the water you added.

Place the filled cup back inside the other one.

Plug the two leads connecting to the resistor into the power supply and place the cover (with the resistor passing through) onto the calorimeter. Pass the PASCO temperature sensor (thermistor) through the second hole in the cover.

Connect the temperature sensor to the receptacle in the trainer board. Connect a lead from the two resistor leads to the DAQ board. Make sure the correct channels are selected in the VI (both inputs should be RSE).

Turn on the power supply and flick the switch on the display to the "AMPS" setting to show current. Set the current to 0.75A, and then switch the display to read the voltage. The "C.C." (constant current) LED on the power supply should be turned on. Start the VI.

The thermistor should read ~15°C (well below room temperature). Record data until the temperature reaches ~35°C, then stop the VI and export your data.

Turn off the power supply. The resistor will be hot--be careful if you decide to open up the calorimeter.

Repeat the experiment a few more times.

## Analysis:
To calculate the specific heat of water, you need to plug values into the specific heat formula.

You have recorded the mass of the water. By subtracting the final recorded temperature from the initial in your data, you can calculate the ∆T you will use. The only remaining unknown value is Q.

In this circuit, nearly all of the energy provided by the power supply is dissipated in the resistor that heats the water (a negligible amount is dissipated in the wiring). Since the current is constant and the voltage remains more or less constant throughout the experiment, you can use the equation P = IV to calculate the power going into the resistor at any given moment, and use the length of time for which the experiment was running to find the total energy delivered and then dissipated as heat in the resistor.

Now that you have all the parameters, you can solve for the specific heat (C) of water. 

# Lab 2.2b: Pressure Cooker Experiment

## Background:

## Materials:
-pressure cooker with pressure relief port cap

-4 masses

-pressure transducer (mounted on pressure cooker)

-hot plate

-thermocouple

-NI DAQ board

-LabView Pressure Cooker VI

-safety glasses

-tongs

## Procedure:
Fill the pressure cooker with about 1 inch of water and place it on the hot plate. Do not turn the hot plate on.

Plug the pressure transducer and thermocouple into the DAQ board. Select the appropriate channels on the VI. The thermocouple should be Differential, while the pressure transducer will be RSE.

Remove the pressure relief port cap from the pressure cooker.

Turn on the hot plate and start the VI. Wait until the water starts to boil (should be at 100°C). You will see the temperature graph flatten out, as the heat energy from the hot plate is used to vaporize the water rather than to continue increasing its temperature.

Use the tongs to carefully place the cap back on the pressure relief port. **Do not remove the cap until the water has cooled after you have finished the experiment.**

You should see the pressure increase. The temperature will once again start to rise, until the water reaches its new boiling point and the graph flattens out once again.

Once the water is boiling again, use the tongs to carefully place a mass on top of the cap. Repeat this process until you have used all four masses.

When you are finished, stop the VI, export your data, and turn the hot plate off.

## Analysis:
For each plateau in temperature (i.e., each new boiling point), record the temperature and corresponding pressure. Plot these points and identify the slope between consecutive points, and compare your data to the vapor pressure vs. temperature graph in Fig. 1.

![](https://www.chem.purdue.edu/gchelp/liquids/vpvst.gif)

** Fig. 1: A vapor pressure vs. temperature graph for water.**

_Taken from chem.purdue.edu_

# Lab 2.2c: Indium Experiment
## Background:
## Materials:
-brass crucible with indium and one end of the thermocouple inside it

-ice bath in thermos

-hot plate

-NI DAQ board

-Phase Change MX LabView VI

## Procedure:
Hang the brass crucible filled with indium from a ring stand so that it rests about 2mm above the surface of the hot plate.

Place one end of the thermocouple into the ice bath, and plug it into channel 0 on the DAQ board.

Open up the Phase Change MX Vi and press run, then turn on the hot plate. Watch as the temperature rises, then eventually levels off, then begins to rise again.

Let it continue to rise until the first time the program blinks the "OVER TEMPERATURE" warning, then remove the hot plate from below the crucible and turn it off.

Allow the indium to cool, once again reaching a plateau in temperature and then beginning to drop again. You can stop recording data once it has dropped several degrees below the plateau.

Your data should resemble the sample data in Fig. 2.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/indium.JPG)

**Fig. 2: The temperature vs. time graph showing the melting point of indium.**



## Analysis:
## Error: