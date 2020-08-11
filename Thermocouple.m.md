```
% Enter your photon name

name = 'PHOTON_NAME';
% Enter the unique access token for your Photon

atoken = 'ACCESS_TOKEN';
% Enter the port your Photon is connected to. If you have trouble with
% this, leave it blank and the Photon will connect via the Cloud (though
% much slower than the port)

port = 'PORT';

g = Photon(name, atoken, port);

%% YOUR CODE HERE
% Write some code to collect data from the amplifier using the analogRead(Port) command.
% You probably want to loop the command at least 5 times and average those values to be more accurate.
% Then convert the voltage from the amplifier to the voltage outputted by the thermocouple
% using the equation for gain. Then use the function volt2temp(voltage) to find the 
% temperature in Celsius.


%% OUR CODE

% For this function, give it an input voltage ranging from 0-9.288mV and it
% will output the temperature corresponding to that voltage in degrees
% Celsius.

function temperature = volt2temp(voltage)
% Error is between -0.02C and 0.015C for this equation.
% Equation and coefficients from:
% http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/temperature-measurement/thermocouple/type-t-calibration-table

if voltage < -0.5
    disp("Voltage should not be negative")
    return;
end

% coefficients for thermocouple equation
v = voltage;
T0 = 135;
v0 = 5.95886;
p1 = 20.325591;
p2 = 3.3013079;
p3 = 0.12638462;
p4 = -0.00082883695;
q1 = 0.17595577;
q2 = 0.0079740521;
q3 = 0;

temperature = T0 + ((v-v0)*(p1+(v-v0)*(p2+(v-v0)*(p3+p4*(v-v0)))))/(1+(v-v0)*(q1+(v-v0)*(q2+q3*(v-v0))));

return;
end
```