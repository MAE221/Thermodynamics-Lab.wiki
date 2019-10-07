Please follow the instructions on this page. You will run the experiment four times, each with a different fuel. The first run will be a calibration run in which you know the energy content of your sample, and use your experimental result to calculate the effective heat capacity for your system. In the next three runs you will determine the energy content of three different substances: carbon, gasoline, and a dry food item of your choice.
For additional information please see [Lab 3 manual](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Measurement%20of%20Heat%20of%20Combustion%20using%20a%20Bomb%20Calorimeter.pdf).

## Setup:

### Wiring up the thermistor:

Connect the thermistor to a power supply and the DAC board using the following circuit on your breadboard (same as the previous labs).

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Thermistor%20Circuit%20Diagram%201.1a.PNG)

Connect the output and ground to Channel 0 on the NI DAQ. Make sure your breadboard is plugged in and turned on. Open the Calorimeter VI on the computer. Select Channel 0 in the drop-down menu and make sure that V. Ref is 5 and R. ratio is 1.3. An example of the completed circuit is illustrated in the figure below:

![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/WiringSetup.JPG)

### Canister setup:

![Canister Setup](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CanisterSetUp.JPG).

Place the lid of the silver canister onto the stand.  Using the wire cutters, cut exactly 10 cm of fuse wire. This length contains 23 calories.
1. Lift up the sleeves on the crucible holder electrodes and thread a small length of the fuse wire through the hole. Wrap excess fuse wire around the electrodes as shown before pulling the tabs down to cover the hole. This procedure ensures an electrical connection exists.
2. Repeat the same procedure on the other electrode leaving the fuse wire loose enough to hang down in the center.
3. Shape the leftover fuse wire into a U shape pattern as shown making sure that it does not touch the edges of the crucible, but is close enough to the sample to ensure ignition.
4. Place the required amount of fuel (see paragraph below) into the crucible and place the crucible back in the crucible holder as shown.

![Fuse Wire Setup](https://github.com/MAE221/Thermodynamics-Lab/blob/master/FuseWiring.JPG)

### Fuel:

Your first run-through will be a calibration run. For this, place the crucible on the scale and tare. Take one tablet of benzoic acid out of the jar and place it in the crucible. Write down the exact weight of the tablet.

For the remaining runs you will place the crucible on the scale, tare, and add 1g of:
1. Carbon 
2. Gasoline
3. Dry food item. 

Write down the exact weight of your fuel.

### Canister Assembly:

Place the lid of the canister onto the canister (step 1) and screw it shut using the lid fastener (step 2) as shown below. Do not tilt your canister, otherwise fuel might fall out of the crucible. Take your assembled canister to Mike. He will use the large oxygen tank to flush the nitrogen out of your canister and then pressurize it to 20 atm (step 3). This will ensure fuel-lean combustion (much more oxygen than fuel). This is necessary so that the product of the reaction does not get in the way of the reaction, and the fuel will combust entirely.

![Canister Assembly ](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CanisterSetUp2.JPG)

### Bomb Calorimeter setup:

Place the silver oval pot into the bomb calorimeter (white pot) such that the extrusions on the bottom are aligned. Place the canister into the bomb calorimeter such that its three feet align with the circle on the bottom as show in step 1 and 2 (otherwise the mixer blade might hit the canister). Insert the two black cables into the lid of the canister (step 3). Either orientation is fine because the point is just to pass a high current through the fuse wire to heat it up.
Fill exactly 2 litres of water into the silver oval pot using the large plastic measuring beacons on the ground next to your desk. If you spill water into the white bucket, you need to empty the silver pot and refill it again because you need exactly 2 litres in the pot for your calibration to be accurate.

![Bomb Calorimeter setup](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CaloSetup.JPG)

Close the lid of the bomb calorimeter. Attach the timing belt around the two rotating parts on the top of the bomb calorimeter. This connects the mixer to its motor. The completed bomb calorimeter setup is shown below.

![Completed Setup](https://github.com/MAE221/Thermodynamics-Lab/blob/master/CompleteBombCaloSetup.JPG)

## Execution:

Turn the black knob on the top of the bomb calorimeter to start the mixer. Start the VI. The temperature recording should be room temperature (around 21°C). If there is a second measurement on your graph, ignore it. 

Now press the silver button on the ignition unit (white metal box next to bomb calorimeter) to ignite your sample. Watch the VI. The temperature should increase by several degrees. Wait for the temperature to equilibrate at its higher value. This might take 10 minutes or so. Once the temperature has equilibrated, stop the VI and save the data.

### Re-setting the experiment:

Turn off the mixer motor and remove the timing belt. Open the bomb calorimeter and place the lid on its stand. Disconnect the two black cables and take the canister out of the bomb calorimeter. The canister is still pressurised! Twist the tall metal knob to open the valve and let the pressure equilibrate. Use a towel to absorb any water that might have collected in the other valve, otherwise it might get pushed into the canister when you re-pressurise, which might prevent your next sample from igniting. Then open the canister and place the lid on its stand. The main part of the fuse wire should have burned away, but the there should be small pieces left under the metal sleeves. Take these pieces out and measure them. Subtract their length from the 10 cm you initially added, and determine how many calories of wire were burned (10 cm = 23 calories). Remove all the water from the bomb calorimeter.

## Analysis:
For this lab, you do not need to submit a full lab report. Instead, each group will submit a short results page by the end of the lab session. Use the following template for your analysis: [Lab Report Template](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab_Report_3_template.docx) (Click on 'View Raw')
1. Calculate the effective heat capacity c using the data from your calibration run and the following equation:
 ![](https://github.com/MAE221/Thermodynamics-Lab/blob/master/bombCalorimeter_eqn1.png) This is the effective heat capacity of your bomb calorimeter, and you will use this value for all consecutive experiments. Calculate the energy content q of each of your samples using the temperature difference before and after ignition and the following equation:
![eqn2|624x178,20%](https://github.com/MAE221/Thermodynamics-Lab/blob/master/bombCalorimeter_eqn2.png)
Enter your calculated values into the table. Then look up the tabulated values for carbon and gasoline (octane) in the "Handbook of Chemistry and Physics" (large blue book next to the scale), convert them to cal/g, and enter them into your table. Calculate the error between your values and the tabulated values as a percentage of the tabulated values.

2. Ask several other groups in your session for their values for the energy content of carbon and gasoline. Calculate the mean and the standard deviation of all the data points.

3. How do your measurements compare to the tabulated values? How do your measurements compare to those from the other groups in your session? Likely there will be some discrepancies. What do you think could be the reason for this?