# These are the instructions and rubric for Lab Report 2 (parts 1 and 2).

Lab Report 2 is due the week of October 14th (it is due on your lab day).  (Monday lab: Mike and/or Claudia will send you the data you need.)

Remember, you will be submitting a group report and an individual report. The group report will contain the abstract, introduction, experimental procedure, and results, and must be a maximum of 5 (single-sided) pages. The individual report will contain the discussion and conclusion, and should reference the results from the group section. This individual report must be a maximum of 2 (single-sided) pages.  MATLAB/Python scripts do not count towards any page limits.  

All lab reports are to be emailed to mae221lab@gmail.com as a PDF. The group portion of the lab should have group member last names, your lab section (Monday, Tuesday, Wednesday or Thursday), and lab number in the filename. For example: Xue_Wilson_Brunner_New-Tolley_Thursday_Lab2.PDF

The individual portion should include your last name, your first name, your lab section and your lab number. For example: Xue_Nan_Tuesday_Lab2.PDF

Your report for this experiment is expected to include:

## Abstract (5%)

A short paragraph summarizing your work, including the task and the results.

## Introduction (5%)

Discuss the scientific concept of the lab. Effectively present the objectives and purpose of the lab.

## Experimental procedure (5%)

Generally describe the procedures. It is best to make sketches.

## Results (55%)
### 2.1a. Temperature sensor
* Plot the measured temperature (dial thermometer) against the output voltage from the thermistor using MATLAB or Python.
* Relate the 10kΩ thermistor’s voltage output (Vout) to resistance using the equation Rt = Vout*Rref/(Vin-Vout). Plot the measured temperature and calculated resistance data and fit a third order polynomial to it. 
* Find the coefficients of the Steinhart-Hart equation from your data. The equation takes the form 

<img src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Steinhart-Hart.png" data-canonical-src="https://github.com/MAE221/Thermodynamics-Lab/blob/master/Steinhart-Hart.png" width="200" height="100" />
![Steinhart-Hart Equation](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Steinhart-Hart.png =250x250)
It can be converted to a third order polynomial (see Steinhart-Hart slides on Blackboard). The coefficients provided by PASCO for this particular sensor are a = 3.35x10^-3, b = 2.56x10^-4, c = 2.38x10^-6, and d = 8.37x10^-8.
* Use the Steinhart-Hart equation (use your set of coefficients) to convert from resistance to temperature, and compare your calculated temperatures to the temperatures measured by the dial thermometer. What does this tell you? 

### 2.1b. Pressure sensors
* Honeywell sensor -- Graph the measured voltage and the calculated pressure along with a linear fit to the data
* Show the equation relating voltage and pressure for the Jual pressure sensor 
* Plot the voltage of the final pressure measured using the Jual sensor against the _k_ of each run along with a linear fit using MATLAB (see [2.1b Analysis Section](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-2.1b-Pressure#analysis-pasco-sensor "Lab 2.1b Analysis Section") for details on _k_).  

### 2.1c. Displacement sensor
* Plot measured voltage against the distance. Include a curve fit.
* Display the curve fit equation.

### 2.2a. Pressure-Volume Diagram (Heat Engine) 
* Present your best pressure-volume diagram showing the processes in the heat engine. The other two should go in the appendix.  Discuss your findings (in particular, discuss the thermodynamic processes at play on the PV diagram) in the discussion section.  

### 2.2b. Ideal gas law analysis  (Ideal Gas Law Syringe) 
* Include your best run chart for the temperature and pressure (similar to [Figure 4](https://github.com/MAE221/Thermodynamics-Lab/blob/master/Ideal%20Gas%201.2b.png "Figure 4") in the manual for [2.2b](https://github.com/MAE221/Thermodynamics-Lab/wiki/Lab-2.2b "Lab 2.2b")). Use all three data sets for the error analysis.  Place the other two diagrams in the appendix. There are additional questions throughout the lab write-up that need to be addressed in this section. 

## Discussion (25%)

Clearly discuss your experimental data. Discuss the trend(s) that your experimental data show(s). Discuss the possible uncertainties in the experiments. Which parameters might lead to an error in your experiments? How can you improve the experiments?  When you present data from multiple different runs, discuss how the different runs compare and why. Provide answers to ANY other questions posed in this document or the lab manuals.

## Conclusion (5%)
Summarize your findings.

## Appendix: MATLAB (or Python) Scripts
You are expected to use MATLAB or Python for this lab (and for all following labs). Gone are the days where handling data in Excel was acceptable.  Now is your chance to learn MATLAB or Python. Your AIs are here to help you.

# Final Note 
Nan Xue outlined areas that need improvement in his email (see Blackboard) for your learning.  Please review the common mistakes listed there and make sure you do not make them again.


