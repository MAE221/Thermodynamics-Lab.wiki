## Objective:
1.	To measure the coefficient of performance of a refrigeration/heat pump cycle.
2.	To plot the state points and the cycle on a Pressure-Enthalpy diagram.
3.	To determine the effect of refrigerant mass flow rate on coefficient of performance.
4.	To measure the electricity consumption of the compressor motor and compare it with the power consumed by the compressor.

## Introduction:
Refrigeration and heat pump cycles are used to provide cooling or heating. In this lab, we will measure the performance of the vapor-compression refrigeration cycle shown in the figure below. The cycle consists of a compressor, condenser, throttle, and evaporator. In this experiment, R-134a is used as the working fluid. 
A compressor raises the pressure of the vapor and hence its temperature. The vapor then passes through a condenser where it releases heat to the surroundings and condenses (the heat rejected in the condenser is a measure of the performance of a heat pump). The liquid leaving the condenser is throttled to the lower pressure and then passes through the evaporator where it is heated to form a vapor (the heat absorbed in the evaporator is a measure of the performance of a refrigerator). The vapor at the exit of the evaporator enters the compressor and the cycle repeats.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_1.png)

## Background:

### Definitions of heat engine and heat pump
A heat engine uses a thermodynamic cycle (a sequence of thermodynamic processes of the working fluid, such as compression, expansion and phase change that starts and ends at the same state) to extract work by transferring heat from a high temperature source to a low temperature environment (Fig. 1a). In this cycle, the heat is transferred from the high temperature reservoir to the low temperature reservoir and the work is done by the working fluid (e.g. water or Freon) involving a cycle of compression, expansion, and phase changes. Similarly, a heat pump (Fig. 1b) is used to pump the heat from a low temperature environment to a high temperature environment by adding external work via the working fluid (think about the air conditioner in your car). The working fluid in a heat pump undergoes a similar thermodynamic cycle to heat engine. Heat pumps have various practical applications in refrigeration and power generation. You can find them everywhere around you. 

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab-t/Lab5_1.png)

When a system at a given initial state goes through a sequence of thermodynamic processes and finally returns to the initial state, the system has executed a thermodynamic cycle (what is the cycle of a gasoline engine?).  Figure 1 shows a simplified schematic of heat engine and heat pump systems connecting low and high temperature heat sources. The system undergoing the heat engine cycle (Fig. 1a) delivers a net work to the surroundings during each cycle, which is called a power cycle. On the other hand, the system which pumps heat from the low temperature object to the high temperature environment by consuming a net work during each cycle is a heat pump or refrigeration system. Therefore, this cycle is called a heat pump or refrigeration cycle (what is the difference between a heat pump and a refrigerator?).

### Performance of refrigeration and heat pump cycle 
Let us now consider the energy balance of the heat pump cycle shown in Fig.1. In the heat pump cycle,   is the total heat transferred into the system from the cold environment and  is the heat discharged by the system to the hot body at each cycle.   is the work required to accomplish the heat transfer of   from the low temperature source to the high temperature source. The quantities, ,  , and   are related by the following energy balance equation (the first law of thermodynamics),
 .                                                                      (1)
Since   is the work input   must be greater than . 
The coefficient of performance (COP) of a refrigeration cycle is defined as the ratio of the amount of heat removed from the cold object to the hot reservoir at each cycle, , to the amount of net work required to accomplish this heat transfer. Thus, the coefficient of performance), , is
  (Refrigeration cycle).                                            (2)

The performance of heat pump is to evaluate how much heat is pumped to the high temperature reservoir by unit work input. Therefore, similarly to the COP definition of the refrigerator, the coefficient of performance of a heat pump can be defined as
                                      (Heat pump cycle).                                                (3)
What is the relation between the two COPs?


## Materials:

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
