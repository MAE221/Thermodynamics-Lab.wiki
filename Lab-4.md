Lab 4: Hot Shower Water Mixing

## Objectives:
1. Measure mass flow rate.
2. Apply conservation of mass and first law of thermodynamic to analyze a system.

### Background:
Mixing is a common process found in many thermodynamic applications from your simple in-home faucet to industrial feedwater heaters used in power plants. Let's look at a model system of an in-home faucet shown in Figure 1:

![T Junction Pipe](https://github.com/MAE221/Thermodynamics-Lab/blob/master/ControlVolume.JPG)

Figure 1.  T Junction Pipe Diagram. Incoming flows (1) and (2) are mixed in the faucet resulting in a mixed flow (3).

The conservation of mass principle states that the change in mass within the control volume is equal to the mass inflow minus the mass outflow. This can be expressed as a rate equation:

![Mass Flow Rate Equation](https://github.com/MAE221/Thermodynamics-Lab/blob/master/MassFlowRateEquation.JPG)

When flow is steady, the mass in the control volume is fixed. Therefore, the change in mass flow rate is zero and the mass balance for a steady process is:

![Steady State Mass Flow Rate Equation](https://github.com/MAE221/Thermodynamics-Lab/blob/master/MassFlowRateEquationSteadyState.JPG)

<img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/MassFlowRateEquationSteadyState.JPG" width="20">

For a general control volume, the rate of energy entering the system can come from heat input <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>in</sub>,  the rate of work done on the control volume <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>in</sub> and, the energy transported into the control volume by the inlet mass flow <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Eout.JPG" width="12"><sub>in</sub> . Similarly, energy can leave the control volume as work output <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Wdot.JPG" width="12"><sub>out</sub>, heat output <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Qdot.JPG" width="12"><sub>out</sub> and, the energy transported out of the control volume by the outlet mass flow <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Eout.JPG" width="12"><sub>out</sub>.

![Energy Balance](https://github.com/MAE221/Thermodynamics-Lab/blob/master/RealEnergyBalance.JPG)

In the case of the system shown in Figure 1 there is no work done by or on the system and we can ignore external heat inputs and outputs (losses due to thermal conduction). Hence the Energy balance equation for the control volume of the steady flow system shown in Figure 1 is:

![Steady State Energy Flow Rate Equation](https://github.com/MAE221/Thermodynamics-Lab/blob/master/EnergyFlowRateEquationSteadyState.JPG)

Where the energy flow rate is given by:

![Steady State Energy Flow Rate Equation](https://github.com/MAE221/Thermodynamics-Lab/blob/master/EnergyFlowRate.JPG)

In this lab, you will be measuring the mass flow rate of two water streams: cold and hot and mixing the two streams in different proportions. The mixing chamber used in this experiment is shown in more detail in Figure 2. Using three thermistors, you will measure the cold stream, hot stream, and mixture temperature. You will apply the first law of thermodynamics in conjunction with continuity principles to calculate the predicted mixture temperature and compare that with measurements.

Question 1) Write down the mass balance expression for the water flowing into and out of the mixing chamber.

Question 2) Write down the energy flow expression for the water flowing into and out of the mixing chamber. Are all these terms (enthalpy, kinetic energy, and potential energy) important in this case?


![Mixing chamber test apparatus](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab4%20-%20WriteUp.JPG)
Figure 2. Details of the mixing chamber used in this experiment.


### Materials:
* Two buckets filled with water (one “cold”, one room temperature “hot”). 
* One empty bucket for collecting discharge.
* Two needle valves (one for cold stream, one for hot stream)
* Graduated cylinder for collecting mixture
* Three hoses and one hose pinch clamp. One hose from cold bucket to needle valve, one from “hot” bucket to needle valve, and one from graduated cylinder to the discharge bucket.
* Three thermistors (pre-wired): one upstream of the cold water needle valve, one upstream of the “hot” water needle valve and one downstream of mixing chamber.
* LabView Hot Shower VI
* NI DAQ board

### Procedure
Connect the cold and hot water hoses to the needle valves and ensure that the discharge hose exit is in the bucket on the ground as shown in Figure 3. The cold water bucket should be filled with a mixture of water and ice while the hot water bucket will be filled with warm tap water.

![Test apparatus](https://github.com/MAE221/Thermodynamics-Lab/blob/master/LabSetup.JPG)
Figure 3. Complete experimental setup. 

Once there is water in the buckets we can measure the flow rate of the hot water. To do this twist the hot flow needle valve to the fully open position measuring the number of turns. Let water flow till all air bubbles are gone. Pinch the discharge line hose clamp and wait for the water to backup in the hose into the cylinder. Start a timer when water reaches a readable start level (1 in Figure 4) and measure the change in volume and over a certain time (2 in Figure 4):

![Mass Flow Rate](https://github.com/MAE221/Thermodynamics-Lab/blob/master/MassFlowRateMeasurement.JPG)
Figure 4. Close up of cylinder used for flow rate measurements.

Once the change in volume of water and time (t) are measured the mass flow rate can be calculated from: 
![Mass Flow Rate](https://github.com/MAE221/Thermodynamics-Lab/blob/master/MassFlowRate.JPG)

Unpinch the discharge line hose clamp and allow the water to discharge. 

Next, open the cold water needle valve to the fully open position. Allow the water to flow until the air bubbles are gone. You should have two steady flows of hot and cold each at the maximum flow condition. Open the Lab View Hot Shower VI and click Run. Observe the three temperatures. Once the three are steady, click save and record the three temperatures and the flow rates.This is case 1 both needle valves at fully open position. 

Repeat the experiment twice more for two other flow rates. Adjust the needle valve of the cold flow to partially open position. Measure the cold flow rate as done previously. Open the hot water valve completely (mass flow rate is known from previous step) and allow the flows to stabilize before recording the temperatures. 

Repeat for a third flow condition of your choice making sure you measure the flow rates (you might need to measure both if you do not pick a flow rate that is already known) and allow the flows to stabilize before measuring the temperature.

### Analysis and Lab report
For each of the three test conditions, apply conservation of mass to determine the exit mass flow rate and apply first law of thermodynamics to determine the exit temperature. Compare the measured exit temperature with the calculated temperature. A full lab report is required for this lab. The grading instructions and rubric can be found here:
[Lab Report 4](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-Report--4)
