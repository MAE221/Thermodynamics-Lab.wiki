# Required Materials
1. Photon
2. Breadboard
3. Multimeter
4. Minigrabber/banana plug cables for your multimeter
5. AD623 amplifier chip
6. 670 or 680 ohm resistor
7. Dial thermometer
8. Thermocouple Type T wire
9. Sharp knife
10. Wires
11. Container for boiling water
12. Container for ice water
13. Ice

# Worksheet
You can find the worksheet [here](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/Lab2_ThermocoupleWorksheet.docx).

# Procedure
## Preliminary Setup
1. Select a container (such as a drinking glass) and fill it with ice
2. Fill the ice container with water. This will serve as the ice bath for the experiment. You can leave the ice bath container in your fridge to keep it cold
3. Select a container that can be used for boiling water, such as a cooking pot, and fill it with water
4. Start the process of boiling the water, such as using a stove. You will not need the boiled water yet

## Thermocouple Type T Wire Setup 
(You should skip this setup since we have made the thermocouples for you in this lab)
1. Take a sharp knife and cut down the middle of about 1 inch of brown wire shielding on the thermocouple wire. Do this for both ends. There might be a small groove that runs down the center of the thermocouple wire and this can help you guide the knife when you make your cut.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/strippedTwire.jpg">                                   
</p>
<p align="center">
   <b>Figure 1: Exposed thermocouple wires after using a knife to cut away the brown shielding</b>   
</p>
2. Use the knife and strip the exposed red and blue wires at both ends.
3. Twisted the exposed leads of the red and blue wires together. It should like the twisted wires shown in Figure 2. Do this for both ends.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/twistedTwire.jpg">                                   
</p>
<p align="center">
   <b>Figure 2: Twisted red and blue wire of the thermocouple wire.</b>   
</p> 

4. Make a note of which side you want to use for your active junction and which side you want to use for your cold junction. Maybe wrap a piece of tape around the brown shielding at one end of the wire to designate one of the junctions.

5. Remove about 2-3 inches of the brown shielding near the middle of your thermocouple wire. One way this can be done is to use your knife and cut around the perimeter of the brown shielding at either end of the portion of wire that you want to remove the brown shielding from. Next, take your knife and cut down the middle of the brown shielding in between the two cuts you just made previously. Now, the brown shielding can be removed.

6. Cut the blue wire in half and strip the blue shielding from both ends of the wire that was just cut. Your modified thermocouple wire is now ready to be used in this lab's circuit.

<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/middlecutTwire.jpg">                                   
</p>
<p align="center">
   <b>Figure 3: Middle portion of thermocouple wire that has been stripped of brown shielding and blue wire has been cut and exposed.</b>   
</p> 



## Photon Circuit Setup
1. Insert the Photon on your breadboard. Make sure your Photon is not being powered: you should never change/build your circuit when it is powered.
2. Insert the AD623 onto the breadboard. Make sure the AD623 straddles the central channel on your breadboard (all pins need to be isolated from one another)
3. Use the following circuit drawing (Figure 4) and pin-out diagram (Figure 5) to build the circuit. Use the Vin pin on your Photon to supply the 5V needed for the AD623. Be aware that pin 1 corresponds to the corner of the chip that has the small circular indent (Figure 6). Take note that pins 3,4,5 are all connected to ground. Remember, you can always double check your resistor's value using the resistance measurement settings on your multimeter. You want to ensure that you have the correct value as that will effect the gain of your circuit. Record that value. Do not worry about making any connections to your thermocouple wire. Those will be handled in a future step.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/circuit.PNG">                                   
</p>
<p align="center">
   <b>Figure 4: Thermocouple circuit using an amplifier to resolve small changes in voltage</b>   
</p>

<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/pin%20config.png">                                   
</p>
<p align="center">
   <b>Figure 5: Pin-out of AD623 amplifier</b>   
</p>

<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/AD623closeup.jpg">                                   
</p>
<p align="center">
   <b>Figure 6: Close-up of AD623 amplifier. The  circle in the upper left corner indicates pin 1 on the pin-out diagram in Figure 2.</b>   
</p>
<!--
4. For the output pin of the AD623, pin 6, you should connect a wire to a 10k Ohm resistor which is then connected to ground. An additional wire should then be connected at the same node as the output voltage from pin 6 (in the same row on your breadboard). The addition of the 10k Ohm resistor lets all of the current from the output pin to be dumped to ground rather than to your multimeter. The freestanding wire at the pin 6 and resistor node will be connected to the input probe of your multimeter. An additional free wire can be connected to ground for the ground connector on your multimeter. At this point your circuit should like Figure 7. Show this circuit to your lab AI.
-->
4. For the output pin of the AD623, connect a freestanding wire. The free male end of the wire will connect to the input terminal of your multimeter. The mini grabber cables will work well for this connection. At this point, your circuit should look like Figure 7. Show this circuit to your lab AI.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/photoncirc_prethermo.jpg">                                   
</p>
<p align="center">
   <b>Figure 7: Photon circuit construction before making any connections to the thermocouple wire or the multimeter.</b>   
</p>

5. Select both blue wires that were cut from the middle of the thermocouple wire. The exposed blue wire that is closest to the active junction will be plugged into the active junction pin of the AD623 (pin 3) and the exposed blue wire that is closest to the cold junction will be plugged into the cold junction pin of the AD623 (pin 2). The blue wire may be pretty thin and you may have trouble connecting it to your breadboard. You can try using your mini grabber cables and some wires to ensure a secure connection.
6. Connect the free wires that were connected to ground and the output pin of the AD623 (pin 6) to the appropriate connections on the multimeter. Your circuit for the multimeter measurements is complete. You can use Figure 8 as a reference.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/ThermoLab_Multimeter_v2.png">                                   
</p>
<p align="center">
   <b>Figure 8: Photon circuit diagram for connecting to multimeter.</b>   
</p>

# Taking Temperature Measurements
1. At this point you will want to have your ice bath and boiled water ready. Place the cold junction inside the ice bath and have the active junction free.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/coldsubmerged.jpg
">                                   
</p>
<p align="center">
   <b>Figure 9: Submerged cold junction of thermocouple wire.</b>   
</p>

2. Plug in your Photon and turn on your multimeter to the 20V setting. At this point, there should be a reading on your multimeter. This value should be around 0.13V. Record the voltage. If the voltages are slightly off, double check the twisted leads of the active and cold junctions. Try to get as many twists in as possible to ensure that the leads of the red and blue wires are touching
3. Try submerging your active junction in the ice bath with the cold junction. The multimeter should be reading 0V. Record the voltage.
4. Once you have your boiling water ready, submerge the active junction in the boiling water. The voltmeter should be reading around 0.6V, but may be less if your water wasn't completely boiling. Record the voltage.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/activeHot.jpg">                                   
</p>
<p align="center">
   <b>Figure 10: Submerged active junction of thermocouple wire in near boiling water.</b>   
</p>

5. Take each of these voltages and divide by the gain of the circuit. The gain can be calculated using Equation 1 and the resistor value. Now compare these compensated values with the values shown in the 
table for a [type T thermocouple](https://www.thermocoupleinfo.com/pdf/type-t-thermocouple-reference-table.pdf) to get a rough idea of the temperatures that you measured and ask yourself if they make sense.  
<p align="center">
  <img width="40%" height="40%" src="
https://render.githubusercontent.com/render/math?math=V_{out} = (1 %2B \frac{100k \Omega}{R_g}) \times V_{in} ">
</p>
<p align="center">
  <b>Equation 1</b>
</p>
6. At this point, if you have recorded the approximately correct voltages outlined in the previous steps, you are ready to take measurements with your Photon. Turn off your Photon and multimeter and disconnect the multimeter from your circuit. You can now take the free wire that was connected to the live terminal (the red one) on your multimeter and connect it to an analog pin on your Photon. The free wire that was connected to the ground terminal of your multimeter can be removed. You can use the diagram in Figure 11 as a reference.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/ThermoLab_Photon_v2.png">                                   
</p>
<p align="center">
   <b>Figure 11: Photon circuit diagram for connecting to an analog pin on the Photon.</b>   
</p>

7. At this point you may want to have some more boiled water ready in case it has cooled off and another ice bath in case the ice has melted. You will now use the [Thermocouple.m](https://github.com/MAE221/Thermodynamics-Lab/wiki/Thermocouple.m) MATLAB script to run through a few experiments. You will need to write your own part of the code to save your temperature recordings. You should try and conduct tests at a few different temperatures (ice bath, room temperature, boiling water, etc.) and make sure you acquire several data points at each temperature so that you can then take an average. <b>While taking measurements with the Photon, you will also need to simultaneously take measurements with the temperature dial, as you will be making comparisons between Photon and dial measurements </b>. Make sure you record all the dial readings. It is also a good idea to let the active junction rest at its new temperature before taking data. <b>Don't forget to fill out the worksheet!
<!--
### <b>While conducting your experiments, make sure you are considering the Lab Report Guidelines on the [Lab 1 Part 2 Thermocouples](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-1-Part-2---Thermocouples) page.
-->