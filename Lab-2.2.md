# Lab 2.2: Pressure Cooker Experiment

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

**Fig. 1: A vapor pressure vs. temperature graph for water.**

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