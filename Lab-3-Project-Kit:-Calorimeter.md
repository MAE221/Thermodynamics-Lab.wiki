# Calorimeter

Calorimetry "is the science of measuring the change of energy involved in a chemical process."  Calorimetry is the measurement of heat, and calorimeters are instruments for measuring heat.  

## Introduction

One simple type of constant pressure calorimeter is the "coffee cup" calorimeter which can be made at home but is not very accurate.  The lab on campus contains a type of constant volume calorimeter called a bomb calorimeter, which is much more accurate but also more complicated.  There are many other types of calorimeters such as isothermal calorimeters, which use phase transitions to maintain a constant temperature while absorbing heat.  you will be using a food calorimeters from Eisco Labs for your experiments at home.  This calorimeter consists of a flask suspended above a food stand in a metal enclosure.   

<img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab3/eiscolabs.jpg" width="400">
<img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab3/Calorimeter.png" width="400">
<p align="center">
  <b>Eisco Labs food calorimeter</b>
</p>

<p align="center">
  <img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab3/bomb_calorimeter.jpg" width="400"
alt="bomb calorimeter">
</p>
<p align="center">
  <b>bomb calorimeter</b>
</p>

## Theory

We cannot measure heat directly.  The bomb and food calorimeters operate by measuring the change in temperature of a fluid that results from the flow of heat we are interested in.  Assuming there is no phase change in the operating fluid, the heat is related to this temperature change by the specific heat equation: 

<p align="center">
  <img width="25%" height="25%" src="
https://render.githubusercontent.com/render/math?math=Q = m c \Delta T">
</p>
<p align="center">
  <b>Specific Heat Equation</b>
</p>

where <br/>
<img src="https://render.githubusercontent.com/render/math?math=Q=\text{heat}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=m=\text{mass}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=c=\text{specific heat}"><br/>
<img src="https://render.githubusercontent.com/render/math?math=\Delta T=\text{change in temperature}"><br/>

Many calorimeters use water as the operating fluid because it has a higher specific heat than most other common substances (1 calorie/gram at standard conditions).  Keep in mind that the specific heat of any substance is typically a function of temperature, but we can often approximate it as constant if our range of temperatures is modest.  

For a more detailed overview on the theory of a bomb calorimeter, checkout [this textbook chapter](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab3/Chapter%202%20Measurement%20of%20Heat%20of%20Combustion%20using%20a%20Bomb%20Calorimeter.pdf).

## Viewing the Bomb Calorimeter on Campus

1. Setup the [Princeton VPN](https://workcontinuity.princeton.edu/remoteaccess)

2. Install the [Amcrest Chrome app](https://chrome.google.com/webstore/detail/amcrest-web-view/oddndbjhpcpopbebhonolceinkbnheih?hl=en-US)

3. In the Chrome browser, navigate to: [chrome://apps/](chrome://apps/)

4. Launch the “Amcrest Web View” app

5. In Amcrest Web View, enter the remote camera's IP address: [http://cee4.princeton.edu/](http://cee4.princeton.edu/)

6. Login:  User = admin  Password = cee102b4

7. You may have to go into the “Setup” tab to do trial-and-error with the “Mirror” and “Flip” settings to get the right image orientation and pan-tilt-zoom response.  

Here is the calibration data for the bomb calorimeter taken during lab:
[Tuesday](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab3/bomb_calibration_Tues.xlsx)

Here is the calibration data for the bomb calorimeter taken during lab:
[Thursday](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab3/Thursday%20Cal%20.982g.xlsx)

## Thermocouple Circuit

The thermocouple circuit that you used in [Lab 1 Part 2](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1-Part-2:-Walkthrough) should be adequate for this project.  However, you will need to edit the MATLAB code from that lab to continuously record temperatures.  Even though we only need the initial and maximum temperatures, it will be helpful to have the full time history in order to properly identify the peak temperature.  Remember to reference the [MATLAB Tutorial](https://github.com/MAE221/Thermodynamics-Lab/wiki/MATLAB-Tutorial) for help with editing the code.  

If you are experiencing issues with your Photon or thermocouple, try using this circuit instead: 

<p align="center">
  <img src="https://raw.githubusercontent.com/MAE221/Thermodynamics-Lab/master/Lab3/Final%20Project_schem.png">
</p>
<p align="center">
  <b>Thermocouple Circuit</b>
</p>

NOTE: Gain will be 1000. Please adjust your code to take this into account. 

## Tips

- Calibrate your temperature instrumentation before taking measurements.  
- Dry samples with large surface area are the most flammable.  If you have trouble igniting your sample, try drying it in an oven and pulverizing it.  
- You don’t need to place your samples on the cork & nail that comes with the calorimeter.  You can use a glass/metal/ceramic dish or make your own stand out of non-flammable materials.  
- Ensure good ventilation for combustion so that you burn as much of your sample as possible.  
- You can adjust the temperatures range you expect to measure by use more or less water in your flask.  
- Repeat experiments several times to get better statistical measurements.  
- You can consider making modifications to your calorimeter to try and improve the measurements.  

## Safety

Perform your experiments in a clean environment that is free of flammable materials.  It is recommended to cover your work space with a sheet of aluminum foil to protect your table and make clean-up easier.  Start testing with small samples to prevent large fires, then you can increase the sample size as needed.  

If you burn yourself, practice basic first aid.  Cool the burned area under running water or apply a cold compress to the burned area.  Please be smart about playing with fire!  