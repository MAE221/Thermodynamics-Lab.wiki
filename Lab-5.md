## Objective:
1.	To plot the state points and cycles on a pressure-enthalpy diagram and a temperature-entropy diagram.
2.	To determine the effect of refrigerant mass flow rate on coefficient of performance.
3.	To measure the electricity consumption of the compressor motor and compare it with the power consumed by the compressor.

## Introduction:
Refrigeration and heat pump cycles are used to provide cooling or heating. In this lab, we will measure the performance of the vapor-compression refrigeration cycle shown in the figure below. The cycle consists of a compressor, condenser, throttle, and evaporator. The working fluid in this experiment is R-134a, a refrigerant used for domestic refrigeration and automobile air conditioners.

A compressor raises the pressure of the vapor and hence its temperature. The vapor then passes through a condenser where it releases heat to the surroundings and condenses. The amount of heat rejected in the condenser is a measure of the performance of a heat pump. The liquid leaving the condenser is throttled to the lower pressure by the expansion valve and then passes through the evaporator where it is heated to form a vapor. The amount of heat absorbed in the evaporator is a measure of the performance of a refrigerator. The vapor at the exit of the evaporator enters the compressor and the cycle repeats.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_1.png)

*Figure 1: Thermodynamic cycle of a refrigerator / heat pump.*

## Background:

### Definitions of heat engine and heat pump
When a system at a given state goes through a sequence of thermodynamic processes and finally returns to the initial state, the system has executed a thermodynamic cycle. A **heat engine** uses a thermodynamic cycle to **extract work by transferring heat from a high temperature source to a low temperature environment** (Figure 2a). The difference in temperature between two places is used to deliver net work to the surroundings. This type of cycle is called a power cycle. A **heat pump** does the reverse (Figure 2b). It **pumps heat from a low temperature environment to a high temperature environment by adding external work** via the working fluid. This type of cycle is called a heat pump or refrigeration cycle. Both types of cycles involve compression, expansion, and phase changes. They have various practical applications in refrigeration and power generation. You can find them everywhere around you, for example in the air-conditioner of a car.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_6.png)

*Figure 2: Two thermodynamic cycles: (a) Heat engine (b) Refrigerator / heat pump.*

### Performance of refrigeration and heat pump cycle 
Let us now consider the energy balance of the heat pump cycle shown in Figure 1. In the heat pump cycle, Q<sub>in</sub> is the total heat transferred into the system from the cold environment and Q<sub>out</sub> is the heat discharged by the system to the hot environment during each cycle. W<sub>cycle</sub> is the work required to accomplish this heat transfer. The quantities, Q<sub>in</sub>, Q<sub>out</sub>, and W<sub>cycle</sub> are related by the first law of thermodynamics:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn1.png)

Since W<sub>cycle</sub> is the work input, Q<sub>out</sub> must be greater than Q<sub>in</sub>. 
We can define two coefficients of performance (COP) for this cycle, one measuring its refrigeration efficiency and the other measuring its heat pump efficiency. The COP of the refrigeration cycle is defined as the ratio of the heat removed from the cold environment, Q<sub>in</sub>, to the net work required to accomplish this heat transfer:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn2.png)

The COP of the heat pump cycle is defined as the ratio of the heat pumped into the hot environment, Q<sub>out</sub>, to the net work required to accomplish this heat transfer:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn3.png)

What is the relation between the two COPs?

### Thermodynamic Cycle of Refrigerator and Heat Pump 
Figure 1 shows a schematic of the heat pump cycle used in this lab experiment. There are four thermodynamic processes in this closed cycle. At **state 1**, the fluid is in gas phase. An electric compressor compresses the gas to a higher pressure and temperature at **state 2**. The gas then passes through a heat exchanger cooled by a water reservoir. It condenses into liquid by transferring heat Q<sub>out</sub> to the surrounding water at a constant pressure. Thus, at **state 3**, the fluid is in a high pressure liquid state. It then passes through an adiabatic expansion valve and both its temperature and pressure drop significantly. Therefore, at **state 4**, the fluid is in a state of partially liquid and partially gas. Finally, the fluid enters into another heat exchanger where it absorbs heat Q<sub>in</sub> from the low temperature water reservoir and vaporizes into gas phase. At this point the fluid has returned to state 1.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_1.png)

*Figure 1: Thermodynamic cycle of a refrigerator / heat pump (repeated for your convenience).*

By comparing the cycle shown in Figure 1 with that in Figure 2b, you see that the bottom and top water reservoirs in Figure 1 are, respectively, the high temperature and the low temperature reservoirs in Figure 2b. The compressor in Figure 1 is the external net work provider in Figure 2b. To clearly understand the cycle, the thermodynamic processes experienced by the refrigerant can be plotted on the pressure-enthalpy (p-h) and temperature-entropy (T-s) diagrams. We will assume:

* the compression is isentropic
* the condensation and vaporisation processes in the two heat exchangers are in constant pressure
* the expansion process in the expansion valve is constant enthalpy (Δh=0)

This idealised cycle is plotted in the p-h and T-s diagrams in Figure 3. The yellow region represents the phase equilibrium of gas and liquid. The thermodynamic cycle can be summarised as

1 -> 2: Isentropic compression (superheated vapour)
2 -> 3: Constant pressure condensation (vapor -> unsaturated liquid)

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn4.png)

3 -> 4: Constant enthalpy expansion (unsaturated liquid phase -> vapour-gas equilibrium)
4 -> 1: Constant pressure vaporisation (vapour-gas equilibrium -> superheated vapour)

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn5.png)

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_8.png)
*Figure 3: Idealized refrigerator and heat pump cycle on the p-h and T-s diagrams.*

### Estimation of the COPs
There are many ways to estimate the COPs depending on how you measure the Q<sub>in</sub>, Q<sub>out</sub>, and W<sub>cycle</sub> in Equation 2.  
       	One way is to measure the Q<sub>in</sub> and/or Q<sub>out</sub> using the water flow rates and temperature increases of in the two water reservoirs, and the W<sub>cycle</sub> for the compressor using an electrical power meter. Thus, the COPs can be calculated from the measured heat fluxes

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn6.png)

and the electrical power for the compressor using Eq.2. Here m is the mass flow rate, C the specific heat, and T the temperature of the cooling water.

Another way is to calculate the Q<sub>in</sub> and/or Q<sub>out</sub> for the COPs from the measured cycle on the p-h and T-s diagrams using the enthalpy changes on p-h diagram or Equations 4 and 5. 
	In the heat of phase transformation lab you learned that the amount of heat associated with the phase transformation of unit mass of the material is the heat of transformation, l<sub>12</sub>=Q/m. From the First Law, the change in the specific internal energy per unit mass of Freon is given by 

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn7.png)

Recall that the phase transition process occurs under constant pressure (Figure 3) and hence the enthalpy change becomes

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn8.png)

Using the p-h and T-s diagrams, you should be able to figure out how to calculate Q<sub>in</sub> and Q<sub>out</sub>, and then the COPs. 

## Materials:

-  A refrigeration/heat pump apparatus instrumented to measure temperatures and pressures of the cycle. Throttle allows adjustment of mass flow rate of refrigerant. An electric meter measures the Watts consumed by the motor driving the compressor. 
- LabView Refrigerator Heat Pump VI
- NI DAQ board

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_2.png)

## Experimental Apparatus

## Procedure:
Connect thermocouples T1, T2, T3, and T4 to channels 0, 1, 2, and 3 on the NI DAQ. 
Adjust the throttle valve to the desired mass flow rate. Wait 15 minutes to reach thermal equilibrium. Run the VI to capture the temperatures. Record the pressures from the pressure gages. Record the mass flow rate and the wattage on the motor. Repeat this three times.

Choose two more mass flow rates at which to repeat the above procedure. You should have three data sets at three distinct refrigerant mass flow rates.

## Analysis:
For each mass flow rate, plot the four states on a P-h diagram, calculate the refrigerator coefficient of performance and the heat pump coefficient of performance. How does it vary with mass flow rate? Perform an error analysis. Compare wattage measured in the motor to the power required by the compressor (based on measured states). How do they compare? Discuss results. A full lab report is required for this lab. The grading instructions and rubric can be found here: [Lab Report 5](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-Report-5)

Refer to this pressure-enthalpy chart for R-134a:

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_3.png)
