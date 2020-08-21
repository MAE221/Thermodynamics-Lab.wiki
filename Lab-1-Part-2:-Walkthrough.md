# Required Materials
1. Photon
2. Breadboard
3. Multimeter
4. Minigrabber/banana plug cables for your multimeter
5. AD623 amplifier chip
6. 670 ohm resistor
7. Dial thermometer
8. Thermocouple Type T wire
9. Wire stripper
10. Sharp knife
11. Several stripped wires
12. Container for boiling water
13. Container for ice water
14. Ice
# Procedure
## Preliminary Setup
1. Select a container (such as a drinking glass) and fill it with ice
Picture
2. Fill the ice container with water. This will serve as the ice bath for the experiment
Picture
3. Select a container that can be used for boiling water, such as a cooking pot, and fill it with water
Picture
4. Start the process of boiling the water, such as using a stove. You will not need the boiled water yet
Picture
## Thermocouple Type T Wire Setup
## Photon Circuit Setup
1. Insert the Photon on your breadboard
2. Insert the AD623 onto the breadboard. Make sure the AD623 straddles the central channel on your breadboard (all pins need to be isolated from one another)
3. Use the following circuit drawing (Figure 1) and pin-out diagram (Figure 2) to build the circuit. Use the Vin pin on your Photon to supply the 5V needed for the AD623. Be aware that pin 1 corresponds to the corner of the chip that has the small circular indent (Figure 3). Take note that pins 3,4,5 are all connected to ground. Remember, you can always double check your resistor's value using the resistance measurement settings on your multimeter. You want to ensure that you have the correct value as that will effect the gain of your circuit. Record that value. Do not worry about making any connections to your thermocouple wire. Those will be handled in a future step.
<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/circuit.PNG">                                   
</p>
<p align="center">
   <b>Figure 1: Thermocouple circuit using an amplifier to resolve small changes in voltage</b>   
</p>

<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/pin%20config.png">                                   
</p>
<p align="center">
   <b>Figure 2: Pin-out of AD623 amplifier</b>   
</p>

<p align="center">
   <img width="65%" height="65%" src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/AD623closeup.jpg">                                   
</p>
<p align="center">
   <b>Figure 3: Close-up of AD623 amplifier. The  circle in the upper left corner indicates pin 1 on the pin-out diagram in Figure 2.</b>   
</p>
4. For the output pin of the AD623, pin 6, you can simply use a stripped wire. This will make it easier to connect to your multimeter. An additional free wire can be connected to ground for the ground connector on your multimeter. At this point your circuit should like Figure 4.
<p align="center">
   <img width="65%" height="65%" src="hhttps://github.com/MAE221/Thermodynamics-Lab/blob/master/Lab1Part2/photoncirc_prethermo.jpg">                                   
</p>
<p align="center">
   <b>Figure 4: Close-up of AD623 amplifier. The  circle in the upper left corner indicates pin 1 on the pin-out diagram in Figure 2.</b>   
</p>
