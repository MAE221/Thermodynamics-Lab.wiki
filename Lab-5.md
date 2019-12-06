## Objective:
1.	To study the heat pump / refrigeration cycle by visualising the state points and cycles on a pressure-enthalpy diagram and a temperature-entropy diagram.
2.	To determine the effect of refrigerant mass flow rate on coefficient of performance.
3.	To assess the efficiency of the compressor motor.

## Introduction:
Refrigeration and heat pump cycles are used to provide cooling or heating. In this lab, we will measure the performance of the vapor-compression refrigeration cycle shown in Figure 1. The cycle consists of a compressor, condenser, throttle, and evaporator. The working fluid in this experiment is R-134a (also known as HFC-134a), a refrigerant used for domestic refrigeration and automobile air conditioners.

A compressor raises the pressure of the vapor and hence its temperature. The vapor then passes through a condenser where it releases heat to the surroundings and condenses. The amount of heat rejected in the condenser is a measure of the performance of a heat pump. The liquid leaving the condenser is throttled back to the lower pressure by the expansion valve, reducing its temperature, and then passes through the evaporator where it is heated by the surroundings to form a vapor. The amount of heat absorbed in the evaporator is a measure of the performance of a refrigerator. The vapor at the exit of the evaporator enters the compressor and the cycle repeats.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab5_1.png)

*Figure 1: Thermodynamic cycle of a refrigerator / heat pump.*

## Background:

### Definitions of heat engine and heat pump
When a system at a given state goes through a sequence of thermodynamic processes and finally returns to the initial state, the system has executed a thermodynamic cycle. A **heat engine** uses a thermodynamic cycle to **extract work by transferring heat from a high temperature source to a low temperature environment** (Figure 2a). The difference in temperature between two places is used to deliver net work to the surroundings. This type of cycle is called a power cycle. A **heat pump** does the reverse (Figure 2b). It **pumps heat from a low temperature environment to a high temperature environment by adding external work** via the working fluid. This type of cycle is called a heat pump or refrigeration cycle. They have various practical applications in refrigeration and power generation. You can find them everywhere around you, for example in the air conditioner of a car.

<img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_6.png" width="400">

*Figure 2: Two thermodynamic cycles: (a) Heat engine (b) Refrigerator / heat pump.*

### Performance of refrigeration and heat pump cycle 
Let us now consider the energy balance of the heat pump cycle shown in Figure 1. In the heat pump cycle,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub> is the total heat transferred into the system from the cold environment and  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub> is the heat discharged by the system to the hot environment during each cycle.  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub> is the work required to accomplish this heat transfer. The quantities,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub>,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub>, and  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub> are related by the first law of thermodynamics:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn1.png)

Since  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub> is the work input,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub> must be greater than  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub>. 
We can define two coefficients of performance (COP) for this cycle, one measuring its refrigeration efficiency and the other measuring its heat pump efficiency. The COP of the refrigeration cycle is defined as the ratio of the heat removed from the cold environment,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub>, to the net work required to accomplish this heat transfer:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn2.png)

The COP of the heat pump cycle is defined as the ratio of the heat pumped into the hot environment,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub>, to the net work required to accomplish this heat transfer:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn3.png)

What is the relation between the two COPs?

### Thermodynamic Cycle of Refrigerator and Heat Pump 
Figure 1 shows a schematic of the heat pump cycle used in this lab experiment. There are four thermodynamic processes in this closed cycle. At **state 1**, the fluid is in gas phase. An electric compressor compresses the gas to a higher pressure and temperature at **state 2**. The gas then passes through a heat exchanger cooled by a fan. It condenses into liquid by transferring heat  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub> to the surrounding at a constant pressure. Thus, at **state 3**, the fluid is in a high pressure liquid state. It then passes through an adiabatic expansion valve and both its temperature and pressure drop significantly. Therefore, at **state 4**, the fluid is in a state of partially liquid and partially gas. Finally, the fluid enters into another heat exchanger where it absorbs heat  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub> from the low temperature surrounding and vaporizes into gas phase. At this point the fluid has returned to state 1.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_1.png)

*Figure 1: Thermodynamic cycle of a refrigerator / heat pump (repeated for your convenience).*

By comparing the cycle shown in Figure 1 with that in Figure 2b, you see that the bottom and top temperature reservoirs in Figure 1 are, respectively, the high temperature and the low temperature reservoirs in Figure 2b. The compressor in Figure 1 is the external net work provider in Figure 2b. To clearly understand the cycle, the thermodynamic processes experienced by the refrigerant can be plotted on the pressure-enthalpy (p-h) and temperature-entropy (T-s) diagrams. We will assume:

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

### Estimation of the Coefficients of Performance
There are many ways to estimate the COPs depending on how you measure the  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub>,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub>, and  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub> in Equation 2. If the heat exchangers are connected to water reservoirs, one way to measure the  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub> and/or  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub> is using the water flow rates and temperature increases of the two water reservoirs, and the  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub> for the compressor using an electrical power meter. Thus, the COPs can be calculated from the measured heat fluxes

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn6.png)

and the electrical power for the compressor using Equation 2. Here m is the mass flow rate, C the specific heat, and T the temperature of the cooling water.

Another way is to calculate the  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub> and  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub> using either the enthalpy changes on the p-h diagram or Equations 4 and 5. The amount of heat associated with the phase transformation of a unit mass of the material is the heat of transformation, l<sub>12</sub>= <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12">/<img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/mdot.png" width="20">. From the First Law, the change in the specific internal energy per unit mass of R-134a is given by 

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn7.png)

Recall that the phase transition process occurs under constant pressure (Figure 3) and hence the enthalpy change becomes

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_eqn8.png)

Using the p-h and T-s diagrams, you should be able to figure out how to calculate  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub> and  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub>, and then the COPs. 

## Materials:

-  A refrigeration/heat pump apparatus with four temperatures sensors and two pressure sensors. A throttle allows adjustment of the mass flow rate of refrigerant. An electric meter measures the Watts consumed by the motor driving the compressor. 
- LabView Refrigerator Heat Pump VI
- NI DAQ board

## Procedure:
![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_12.jpeg)

*Figure 4: Top view of the experimental setup.*

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_13.jpeg)

*Figure 5: Front view of the experimental setup.*

Make sure that the four thermocouples are connected to channels 0, 1, 2, and 3 on the NI DAQ. Turn on the power supply powering the two fans. Then plug the power cord for the compressor into the watt meter. Do not run the compressor without running the fans, as this will cause the compressor to overheat. Make sure not to touch the fans or get clothing/hair caught in it, as this will damage the fans and might hurt you.

Hold your hand behind each of the heat exchangers. One should feel cold and the other slightly warm. Which must be the condenser and which the evaporator? Use the two images above to locate the evaporator, compressor, condenser, and expansion valve in your setup, and trace the full path of the refrigerant through your apparatus.  Make sure you understand how the above description of the thermodynamic cycle of a heat pump applies to this setup. In which direction does the refrigerant flow through the apparatus? In which parts of the path is the fluid a gas, and in which parts is it a liquid? The blue dial shows the pressure in the evaporator, P1. Since the evaporation process happens at constant pressure, P1 is the pressure at stages 4 and 1. The red dial shows the pressure in the condenser, P2. Since the condensation process also happens at constant pressure, P2 is the pressure at stages 2 and 3.

The mass flow rate is shown on the dial on the front of the apparatus in units of kg/hr. Read the top of the ball. You will conduct this experiment at three different mass flow rates. Choose three mass flow rates between 2 and 6 kg/hr. Do not run the apparatus above 6 kg/hr. Using the silver knob on the front of the apparatus, adjust the expansion valve to the desired mass flow rate. Wait 15 minutes for the cycle to reach thermal equilibrium.  Record the pressures from the pressure gages, using the outermost scale on the dials. Record the mass flow rate and the wattage on the motor. Run the Heat Pump Refrigerator VI. Enter the pressures from the dials on your apparatus in the Labview fields labeled P1 and P2. If your pressures are changing over time, your system has not yet reached equilibrium. You should see four lines on the Labview graph. Each one shows the temperature at a stage of the cycle. Record data for at least 10 seconds, then stop the VI, export the data, and compute the average value of each temperature. Repeat this for the other two mass flow rates you chose. You should have a total of three data sets, one at each mass flow rate.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_10.png)

*Figure 6: Schematic of the experimental setup.*

## Analysis:
You will now use your pressure and temperature measurements to draw the thermodynamic cycles of your apparatus onto the pressure-enthalpy and temperature-entropy diagrams shown below. You will be provided with hardcopy versions of the diagrams. For your lab reports, feel free to use these pdf versions of the [ph-diagram](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/ph_diagram.pdf) and the [Ts-diagram](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Ts_diagram.pdf). Your cycles should look approximately like the cycles shown in Figure 3. Use a pencil for this exercise so that you can erase it if you make a mistake.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_8.png)

*Figure 3: Idealized refrigerator and heat pump cycle on the p-h and T-s diagrams (repeated here for your convenience).*

Begin with the pressure-enthalpy diagram. Draw two horizontal lines representing P1 and P2. The dials on the apparatus measure pressure in psig, so you will need to convert your measurements to Pa and add atmospheric pressure before using the diagrams. For each of the four temperatures you measured, find the corresponding constant temperature line on the diagram, and the appropriate intersection with the pressure lines you drew. Each intersection should represent one of the four stages of the cycle. Remember, P1 is the pressure at stages 1 and 4, P2 is the pressure at stages 2 and 3. Label all stages. Draw the paths connecting the stages, keeping in mind which quantity (temperature, enthalpy, ...) is constant during the transition. Indicate which line corresponds to the evaporator, compressor, condenser, and expansion valve, respectively.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_3.png)

Now look at the temperature-entropy diagram. Find the constant pressure lines corresponding to P1 and P2. Find the points on these lines corresponding to the temperatures you recorded at each stage. You will notice that stage 4 is in a gas-liquid equilibrium, so that temperature and pressure are not sufficient to locate the point on the diagram. Use your p-h diagram to find the enthalpy at stage 4. Unfortunately, the isenthalpic lines are not shown in the equilibrium range of the T-s diagram provided, but you can assume that they are basically vertical in this range (ask Mike if you're confused about this). Do your best guess as to where the isenthalpic line intersects with the isobaric line to find point 4. Again, label all stages, draw the paths connecting the stages, keeping in mind which quantity is constant during the transition, and indicate which process each line represents. If you are unsure about the shape of your cycle, refer to Figure 3.

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab%205/Lab5_14.png)

Using your enthalpy diagram and Equation 8, find the heat of transformation for the evaporator, l<sub>41</sub>, and the heat of transformation for the condenser, l<sub>23</sub>. Using these values and the mass flow rate, calculate  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub> and  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub>. You will need to convert the mass flow rate from kg/hr to kg/s. Then find  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub>, the refrigerator coefficient of performance, and the heat pump coefficient of performance, using Equations 1, 2, and 3. Compare the wattage used by the compressor motor to the work done by the compressor,  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>cycle</sub>, and calculate the efficiency of the compressor.

Repeat this process for each of your three mass flow rates.

## Discussion
Do your cycles perfectly follow the iso-lines you expected them to follow? If not, what might have caused the deviations? This question does not apply to the cases when you had to use the iso-lines to locate a point.

Why is the pressure constant during the evaporation and condensation processes?

The fluid flowing through the mass flow rate cylinder is the working fluid  (at state 3). When the apparatus is initially turned on (not in equilibrium), you can see bubbles in the cylinder. After a few minutes, the bubbles disappear. Explain this phenomenon.

What is the visual representation of specific work in your T-s diagram? What is the visual representation of specific heat in and specific heat out? This might help you answer the next question.

What effect does the mass flow rate have on the shape and position of the thermodynamic cycles? Describe the trends you observe in the different properties you recorded, and try to explain these trends. If you already described them in the results section, you don't need to describe them again.

How do the coefficients of performance vary with mass flow rate? How are the COPs of the refrigeration and heat pump stages mathematically related to each other?

What is the efficiency of the compressor at each mass flow rate? What could account for the losses you observed?

A full lab report is required for this lab. The grading instructions and rubric can be found here: [Lab Report 5](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-Report-5)

