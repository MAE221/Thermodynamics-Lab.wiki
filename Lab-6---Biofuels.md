# Objective

* Measure the heat of combustion of Biofuels per unit mass or per unit mole, in oxygen using the Bomb Calorimeter. 

# Introduction
## Definition

__Heat of combustion__ is a very important parameter in choosing fuels for vehicles from transportation to rocket propulsion. A higher heat of combustion usually implies higher engine efficiency and propulsion performance.

Heat of combustion depends on the thermodynamic process and the final combustion products. There are two different ways to define the heat of combustion depending on whether the combustion process occurs at constant volume (e.g. gasoline engine) or at constant pressure (e.g. gas turbine engine).  __For constant volume combustion__, if the initial temperature is the __same__ as the final temperature, the change of internal energy will be converted to thermal energy: *the heat of combustion at constant volume*

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math={\Delta}Q = Q_R - Q_P = U_P - U_R = {\Delta}U_{P-R}">
</p>
<p align="center">
  <b>Equation 1</b>
</p>

Here Q is the total heat and U the total internal energy, and R and p indicate the initial reactants and the final products respectively. Similarly, for __constant pressure combustion__ with the __same__ initial and final temperatures, the change of enthalpy will be converted to thermal energy: *the heat of combustion at constant pressure*

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math={\Delta}Q = Q_R - Q_P = H_P - H_R = {\Delta}H_{P-R}">
</p>
<p align="center">
  <b>Equation 2</b>
</p>

Here H is the total enthalpy, H = U + pV, P is the pressure, and V is the total volume.  Therefore, from above definition, the difference in the heat of combustion between the constant pressure and the constant volume combustion is 

<p align="center">
  <img width="30%" height="30%" src="
https://render.githubusercontent.com/render/math?math={\Delta}H_{P-R} - {\Delta}U_{P-R} = p(V_P - V_R) = (n_P - n_R)RT">
</p>
<p align="center">
  <b>Equation 3</b>
</p>

Here n is the total mole number, T is the gas temperature, and R is the gas constant. 

## Heat of combustion of hydrocarbon fuels

Let us consider the constant volume combustion of one mole of hydrocarbon fuel in oxygen. The ideal chemical reaction (completely burned) can be written as

<p align="center">
<img src="https://latex.codecogs.com/svg.image?Hydrocarbon&space;fuel&space;&plus;&space;aO_2&space;{\rightarrow}&space;Products&space;&plus;&space;Q" title="Hydrocarbon + aO_2 {\rightarrow} Products + Q" />
<p align="center">
  <b>Equation 4</b>
</p>

where a is the __stoichiometric coefficient__, which means one mole fuel needs a mole oxygen to burn completely. If we can measure the combustion heat release Q, the __heat of combustion__ (q) can be simply calculated by

<p align="center">
  <img width="10%" height="10%" src="
https://render.githubusercontent.com/render/math?math=q = Q/m">
</p>
<p align="center">
  <b>Equation 5</b>
</p>

where m is the mass of fuel. Therefore, the question becomes how to ensure the complete combustion and how to measure the combustion heat release Q. To ensure a *complete combustion of fuel*, the amount oxygen __must__ be larger than the oxygen required for complete oxidization of fuel. For example, for methane (CH4) combustion in oxygen, the combustion reaction in Eq. 4 becomes

<p align="center">
  <img src="https://latex.codecogs.com/svg.image?CH_4&space;&plus;&space;2O_2&space;{\rightarrow}&space;CO_2&space;&plus;&space;2H_2O" title="CH_4 + 2O_2 {\rightarrow} CO_2 + 2H_2O" />
</p>
<p align="center">
  <b>Equation 6</b>
</p>

Therefore, one mole CH4 needs two moles of oxygen to completely consume CH4 and form CO2 and H2O. The __stoichiometric fuel/oxygen ratio__ can therefore be given by

<p align="center">
<img src="https://latex.codecogs.com/svg.image?(F/A)_s&space;=&space;\frac{m_{fuel}}{m_{air}}&space;=&space;\frac{16}{64}&space;" title="(F/A)_s = \frac{m_{fuel}}{m_{air}} = \frac{16}{64} " />
</p>
<p align="center">
  <b>Equation 7</b>
</p>

In *fuel lean* and *fuel rich* cases, the *fuel/air ratio* (__FAR__) are respectively less and larger than the stoichiometric FAR. As such, it is convenient to use the ratio of actual FAR to the stoichiometric FAR to determine whether the mixture is fuel rich or fuel lean. This ratio is termed the __*mixture equivalence ratio*__,<img src="https://latex.codecogs.com/svg.image?\phi&space;" title="\phi " />, and is defined as

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\phi&space;=&space;\frac{FAR}{FAR_{stoich}}&space;" title="\phi = \frac{FAR}{FAR_{stoich}} " />
</p>
<p align="center">
  <b>Equation 8</b>
</p>

<p align="center">
<img src="https://latex.codecogs.com/svg.image?\phi&space;>&space;1&space;" title="\phi > 1 " />, Fuel rich
</p>
<p align="center">
<img src="https://latex.codecogs.com/svg.image?\phi&space;=&space;1&space;" title="\phi = 1 " />, Stoichiometric
</p>
<p align="center">
<img src="https://latex.codecogs.com/svg.image?\phi&space;<&space;1&space;" title="\phi < 1 " />, Fuel lean
</p>

Therefore, <img src="https://latex.codecogs.com/svg.image?\phi" title="\phi" /> larger, equal, and less than unity denotes fuel rich, stoichiometric, and fuel lean conditions, respectively,. Thus, from the above discussions and Eq.4, to completely consume the fuel in a combustion process, the oxygen mass (see Eq. 4) must be 

<p align="center">
<img src="https://latex.codecogs.com/svg.image?m_{O_2}&space;=&space;pV/RT&space;\geq&space;32a*m_F" title="m_{O_2} = pV/RT \geq 32a*m_F" />
</p>
<p align="center">
  <b>Equation 9</b>
</p>

In fact, in the experiment, you know the mass of fuel (<img src="https://latex.codecogs.com/svg.image?m_F" title="m_F" />) and chamber volume V. The amount of oxygen is determined by the oxygen pressure in Eq.9. To measure the heat release Q for constant volume combustion, Eq.1 tells you that you need a system that has a very large heat capacity to absorb the combustion heat release and to keep the final temperature very close to the initial temperature. 

# Setting Up the Bomb Calorimeter
## Wiring the thermistor

Measuring the temperature rise of the calorimeter due to the combustion of fuels requires a thermistor, precision 10k ohm resistor, breadboard and the 4.8V Photon power supply. A thermistor is a temperature sensitive resistor where its resistance is inversely proportional to temperature. We will be using a Pasco thermistor wand (<b>Figure 1</b>). It’s resistance is 10k ohms at 21 deg C. 

<p align="center">
<img width="25%" height="25%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab_6/Thermistor.jpg" />
</p>
<p align="center">
  <b>Figure 1:</b> Pasco thermistor wand
</p>

We will be using a Voltage Divider Circuit. The transfer function for this circuit is:

<p align="center">
<img src="https://latex.codecogs.com/svg.image?V_{out}&space;=&space;\frac{R_2}{R_1&space;&plus;&space;R_2}&space;*&space;V_{in}" title="V_{out} = \frac{R_2}{R_1 + R_2} * V_{in}" />
</p>
<p align="center">
  <b>Equation 10</b>
</p>

Where <img src="https://latex.codecogs.com/svg.image?V_{out}" title="V_{out}" /> is the voltage out of the junction between <img src="https://latex.codecogs.com/svg.image?R_1" title="R_1" /> and <img src="https://latex.codecogs.com/svg.image?R_1" title="R_2" /><br/>
<img src="https://latex.codecogs.com/svg.image?R_1" title="R_1" /> is the Pasco Thermistor<br/>
<img src="https://latex.codecogs.com/svg.image?R_2" title="R_2" /> is the 10kOhm precision resistor<br/>
<img src="https://latex.codecogs.com/svg.image?V_{in}" title="V_{in}" /> is the 4.8V power supply from the Photon<br/>
Construct the circuit in the following Schematic:

<p align="center">
<img width="50%" height="50%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab_6/Voltage%20Divider.PNG" />
</p>
<p align="center">
  <b>Figure 2:</b> Voltage divider circuit schematic
</p>

Then connect the output of the voltage divider to the "A1" pin on the photon as shown in figure 3.

<p align="center">
<img width="50%" height="50%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab_6/Photon%20Circuit.jpg" />
</p>
<p align="center">
  <b>Figure 3:</b> Photon Circuit
</p>

## Calibration of the Bomb Calorimeter

The calibration involves the operation of the calorimeter on a standard fuel sample (e.g. benzoic acid) from which the energy equivalent or effective heat capacity can be determined.  The effective heat capacity (W) of the bomb calorimeter is the heat required to raise its temperature by one degree, expressed in cal/K.  

Example of calibration: By assuming a complete combustion and that the change of the heat capacity of the gas mixture before and after combustion is negligible compared with total heat capacity of water and calorimeter, the effective heat capacity can be obtained by the ratio of total heat release to the change of the temperature before and after the combustion 

<p align="center">
<img src="https://latex.codecogs.com/svg.image?C&space;=&space;\frac{qm_F&space;&plus;&space;l_{wire}q_{wire}}{{\Delta}T}" title="C = \frac{qm_F + l_{wire}q_{wire}}{{\Delta}T}" />
</p>
<p align="center">
  <b>Equation 10</b>
</p>

where, <br/>
C: energy equivalent of the bomb calorimeter (cal/K),<br/>
q : heat of combustion of the standard fuel sample per unit mass at constant volume combustion in oxygen (e. g. benzoic acid q = 6,318 cal/g),<br/>  
<img src="https://latex.codecogs.com/svg.image?m_F" title="m_F" /> : mass of the standard fuel sample (g),<br/>
<img src="https://latex.codecogs.com/svg.image?l_{wire}" title="l_{wire}" />: length of the wire (cm),<br/>
<img src="https://latex.codecogs.com/svg.image?q_{wire}" title="q_{wire}" />: heat of combustion per centimeter of the ignition wire (2.3 cal/cm),<br/>
ΔT = change of temperature before and after combustion (K).

<p align="center">
<img width="50%" height="50%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab_6/BombCalorimeterSchematic.PNG" />
</p>
<p align="center">
  <b>Figure 4:</b> Bomb calorimeter schematic
</p>