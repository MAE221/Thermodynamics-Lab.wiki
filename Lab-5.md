### Objectives:
1.	To measure the coefficient of performance of a refrigeration/heat pump cycle.
2.	To plot the state points and the cycle on a Pressure-Enthalpy diagram.
3.	To determine the effect of refrigerant mass flow rate on coefficient of performance.
4.	To measure the electricity consumption of the compressor motor and compare it with the power consumed by the compressor.

### Background:
Refrigeration and heat pump cycles are used to provide cooling or heating. In this lab, we will measure the performance of the vapor-compression refrigeration cycle shown in the figure below. The cycle consists of a compressor, condenser, throttle, and evaporator. In this experiment, R-134a is used as the working fluid. 
A compressor raises the pressure of the vapor and hence its temperature. The vapor then passes through a condenser where it releases heat to the surroundings and condenses (the heat rejected in the condenser is a measure of the performance of a heat pump). The liquid leaving the condenser is throttled to the lower pressure and then passes through the evaporator where it is heated to form a vapor (the heat absorbed in the evaporator is a measure of the performance of a refrigerator). The vapor at the exit of the evaporator enters the compressor and the cycle repeats.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_1.png)

### Materials:

-  A refrigeration/heat pump apparatus instrumented to measure temperatures and pressures of the cycle. Throttle allows adjustment of mass flow rate of refrigerant. An electric meter measures the Watts consumed by the motor driving the compressor. 
- LabView Refrigerator Heat Pump VI
- NI DAQ board

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_2.png)

### Procedure:
Connect thermocouples T1, T2, T3, and T4 to channels 0, 1, 2, and 3 on the NI DAQ. 
Adjust the throttle valve to the desired mass flow rate. Wait 15 minutes to reach thermal equilibrium. Run the VI to capture the temperatures. Record the pressures from the pressure gages. Record the mass flow rate and the wattage on the motor. Repeat this three times.

Choose two more mass flow rates at which to repeat the above procedure. You should have three data sets at three distinct refrigerant mass flow rates.

### Analysis:
For each mass flow rate, plot the four states on a P-h diagram, calculate the refrigerator coefficient of performance and the heat pump coefficient of performance. How does it vary with mass flow rate? Perform an error analysis. Compare wattage measured in the motor to the power required by the compressor (based on measured states). How do they compare? Discuss results. A full lab report is required for this lab. The grading instructions and rubric can be found here: [Lab Report 5](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-Report-5)

Refer to this pressure-enthalpy chart for R-134a:

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_3.png)
