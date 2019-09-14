# Lab 1.2: Pressure Cooker Experiment

## Objective
Use Use pressure cooker to measure and plot the saturation pressure curve for water.

## Materials:
* pressure cooker with pressure relief port cap

* 4 (or 3) masses

* pressure transducer (mounted on pressure cooker)

* hot plate

* thermocouple

* NI DAQ board

* [LabView Pressure Cooker VI](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.2-LabView)

* safety glasses

* tongs

## Procedure:

**Please see the details for the experiments in the [walkthrough](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.2-walkthrough).**

**Please see the guide of the [LabView](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.2-LabView).**

Fill the pressure cooker with about 1 inch of water and place it on the hot plate. Do not turn the hot plate on.

Plug the pressure transducer and thermocouple into the DAQ board. Select the appropriate channels on the [LabView](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.2-LabView). The thermocouple should be Differential, while the pressure transducer will be RSE (referenced single-ended).

Remove the pressure relief port cap from the pressure cooker.

Turn on the hot plate and start the [LabView](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.2-LabView). Wait until the water starts to boil (should be at 100°C). You will see the temperature graph flatten out, as the heat energy from the hot plate is used to vaporize the water rather than to continue increasing its temperature.

Use the tongs to carefully place the cap back on the pressure relief port. **Do not remove the cap until the water has cooled after you have finished the experiment.**

You should see the pressure increase. The temperature will once again start to rise, until the water reaches its new boiling point and the graph flattens out once again.

Once the water is boiling again, use the tongs to carefully place a mass on top of the cap. Repeat this process until you have used all four masses.

**This time you need to repeat the experiments three times**.

When you are finished, stop the [LabView](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1.2-LabView), export your data, and turn the hot plate off.

## Analysis:
For each plateau in temperature (i.e., each new boiling point), record the temperature and corresponding pressure. Plot these points and identify the slope between consecutive points, and compare your data to the vapor pressure vs. temperature graph in Fig. 1.

![](https://www.chem.purdue.edu/gchelp/liquids/vpvst.gif)

**Fig. 1: A vapor pressure vs. temperature graph for water.**

(Taken from chem.purdue.edu)

## Lab Write-Up:
See the instruction of the [Lab Report 1](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-Report-1).