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

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_6.png)
*Figure 1: Schematic of two important cycles: (a) Heat engine cycle, (b) Refrigeration and heat pump cycle.*

When a system at a given initial state goes through a sequence of thermodynamic processes and finally returns to the initial state, the system has executed a thermodynamic cycle (what is the cycle of a gasoline engine?).  The figure above shows a simplified schematic of heat engine and heat pump systems connecting low and high temperature heat sources. The system undergoing the heat engine cycle (Fig. 1a) delivers a net work to the surroundings during each cycle, which is called a power cycle. On the other hand, the system which pumps heat from the low temperature object to the high temperature environment by consuming a net work during each cycle is a heat pump or refrigeration system. Therefore, this cycle is called a heat pump or refrigeration cycle (what is the difference between a heat pump and a refrigerator?).

### Performance of refrigeration and heat pump cycle 
Let us now consider the energy balance of the heat pump cycle shown in Figure 1. In the heat pump cycle, Q<sub>in</sub> is the total heat transferred into the system from the cold environment and Q<sub>out</sub> is the heat discharged by the system to the hot body at each cycle. W<sub>cycle</sub> is the work required to accomplish the heat transfer of Q<sub>in</sub> from the low temperature source to the high temperature source. The quantities, Q<sub>in</sub>, Q<sub>out</sub>, and W<sub>cycle</sub> are related by the following energy balance equation (the first law of thermodynamics),
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn1.png)

Since W<sub>cycle</sub> is the work input, Q<sub>out</sub> must be greater than Q<sub>in</sub>. 
The coefficient of performance (COP) of a refrigeration cycle is defined as the ratio of the amount of heat removed from the cold object to the hot reservoir at each cycle, Q<sub>in</sub>, to the amount of net work required to accomplish this heat transfer. Thus, the coefficient of performance) is
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn2.png)

The performance of heat pump is to evaluate how much heat is pumped to the high temperature reservoir by unit work input. Therefore, similarly to the COP definition of the refrigerator, the coefficient of performance of a heat pump can be defined as
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn3.png)

What is the relation between the two COPs?

### Thermodynamic Cycle of Refrigerator and Heat Pump 
Figure 2 shows the schematic of the heat pump cycle used in the lab experiment using Freon as the working fluid (refrigerant). There are four important thermodynamic processes in a closed cycle. At state 1, Freon is in gas phase. First, an electric compressor is used to compress the Freon gas from state 1 to a high pressure and high temperature state 2. Second, Freon gas at state 2 passes through a heat exchanger cooled by a water reservoir and condenses into liquid by liberating its energy (Q<sub>out</sub>) to the surrounding water at a constant pressure (left). At state 3, Freon is in a high pressure liquid state. Third, Freon undergoes an adiabatic expansion valve and both its temperature and pressure drop significantly after the expansion. Therefore, at state 4, Freon is in an equilibrium state between liquid and gas phases. Finally, Freon at state 4 enters into another heat exchanger (right) where it absorbs heat (Q<sub>in</sub>) from the low temperature water reservoir and vaporizes into gas phase and goes back to the initial state 1. 

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_7.png)
*Figure 2: Thermodynamic cycle of the Freon refrigerant.*

By comparing the cycle shown in Fig.2 with that in Fig.1b, it is easy to understand that the left and right water reservoirs in Fig.2 are, respectively, the high temperature and the low temperature reservoirs in Fig.1b. The compressor in Fig.2 is the external net work provider in Fig.1b. In order to clearly understand the cycle, the thermodynamic processes experienced by the refrigerant need to be simplified and plotted on the pressure-enthalpy (p-h) and temperature-entropy (T-s) diagrams. The assumptions will be: a. the compression is isentropic, b. the condensation and vaporization processes in the two heat exchangers are in constant pressure, and c. the expansion process in the expansion valve is constant enthalpy (Δh=0). This idealized cycle is plotted in the p-h and T-s diagrams in Fig.3. Note that the yellow region represents the phase equilibrium of gas and liquid. The thermodynamic cycle can be summarized as

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn4:5.png)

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
