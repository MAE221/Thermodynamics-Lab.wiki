```
% Enter your photon name
name = 'PHOTON_NAME';
% Enter the unique access token for your Photon
atoken = 'ACCESS_TOKEN';
% Enter the port your Photon is connected to. If you have trouble with
% this, leave it blank and the Photon will connect via the Cloud (though
% much slower than the port)
port = 'PORT';

vIn = 4.8;
pMax = 34473.8;
pMin = -34473.8;

g = Photon(name, atoken, port);

%% YOUR CODE HERE


% Note: create variable vOut. vOut should be the voltages outputted by the
% pressure sensor.
pressureApp = transferFunction(vIn, vOut, pMin, pMax);

%% OUR CODE

% This function will take in the input voltage, output voltage, minimum
% pressure, and maximum pressure and output the pressure difference
% detected.

function pressureDiff = transferFunction(vIn, vOut, pMin, pMax)
 
pressureDiff = pMin + (pMax-pMin)/0.8 * (vOut/vIn - 0.1);

end
```