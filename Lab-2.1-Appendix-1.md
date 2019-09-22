# Appendix 1 -- Using the LabVIEW VI for Lab 2

OOOOO Where do I mention the 5 page page limit? Do they get the template PDF? Should this go in my PPT?  

1. Start the VI
2. Channel selection (pick one that matches the NI DAQ box; e.g. aio = analog input 0)
3. Add the current sampled value to the list of pre-scaled values (Hit this when you want to collect a data point.)
4. Undo the previous captured sample
5. An array of scaled reference values (you enter these)
6. List of pre-scaled values (voltage, temperature, displacement, or mass (depending on your scale))
7. Graph of the data in the pre-scaled array vs. the acquired data
8. The up arrow reduces the size of the array.  The down arrow increases it.  You should adjust the size of the array for the number of data points you hope to take.
9. Hitting Save will save a valid 2D array of pre-scaled and scaled values and open Excel with the data. Hitting Cancel will restart the program.

