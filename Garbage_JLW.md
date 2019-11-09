

### Implementation Files
* lv.cc
* ddo.cc
* ab2.cc
* euler.cc
* rk4.cc
* ode_solve.cc

### Other Files
* Makefile
* Readme.md

## Instructions for Use
### Build

Type ```$ make all```.

### Re-build

Type ```$ make clean``` before attempting to redo the build.

### Input Parameters
Input: ./ode_solve <model> <parameters> <initial conditions> <integration method> <timestep> <number of steps>
Example: ./ode_solve lv "2.0 1 0.25 1.0" "0.0 4.0 2.0" euler 1.885 10

#### For Lotka-Volterra, the parameters are:
1. alpha
2. beta
3. delta
4. gamma

Where alpha is the _per capita_ birth rate of rabbits, beta is the _per capita_ death rate of rabbits,
delta is the _pre capita_ reproduction rate of foxes for each rabbit consumed, and gamma is the _per ca
pita_ death rate of unfed foxes.

#### For DDOscillator, the parameters are:
1. omega
2. F
3. beta
4. omega_0

Where omega is the driving frequency, F is the driving amplitude, beta is the damping coefficient, and omega0 is the natural frequency.
                                                                                    