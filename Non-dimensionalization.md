## Input quantities and their relationship to non-dimensionalization

HiFiLES uses the standard non-dimensionalization conventions. _Italics_ implies the variable is non-dimensional, **bold** implies the variable is a physical, dimensional quantity.

The following quantities are specified in the input file:
* _dt_ -- time-step (non-dimensional)
* _gamma_ -- ratio of specific heats of the fluid (non-dimensional)
* _prandtl_ -- Prandtl number (non-dimensional)
* **S_gas** -- Sutherland temperature from Sutherland's law (dimensional, should be consistent with T_gas)
* **T_gas** -- temperature used in Sutherland's law (dimensional, should be consistent with S_gas)
* **R_gas** -- gas constant (dimensional, should be consistent with T_gas and S_gas)
* **mu_gas** -- dynamic viscosity (dimensional)
* _Mach_free_stream_ -- mach number (non-dimensional)
* _Re_free_stream_ -- Reynolds number (non-dimensional)
* **L_free_stream** -- reference length (dimensional)
* **T_free_stream** -- temperature of the fluid in the free stream (dimensional)

## Non-dimensional computed quantities
From these inputs, quantities are non-dimensionalized as follows:
### Speed
* _U_ = {**U** } / { (_Mach_free_stream_ * sqrt( _gamma_ * **R_gas** * **T_free_stream**)}

where **U** is the current speed.

### Time
* _dt_ = {**dt** * _Mach_free_stream_ * sqrt( _gamma_ * **R_gas** * **T_free_stream**) } / {**L_free_stream**}

### Pressure
* _p_ = {**p** } / { **rho_ref** * **u_ref**^2}

where density, **rho_ref**, comes from the definition of the Reynolds number
* **rho_ref** = {**mu_gas** * _Re_free_stream_ } / {_Mach_free_stream_ * sqrt(_gamma_ * **R_gas** * **T_free_stream**) * **L_free_stream** }

and speed, **u_ref**, comes from the definition of the Mach number
* **u_ref** = _Mach_free_stream_ * sqrt(_gamma_ * **R_gas** * **T_free_stream**)

As a result,
### Length
* _dx_ = {**dx**} / { **L_free_stream** }

## Interpreting the time and quantities output by HiFiLES and the mesh dimensions
To transform non-dimensional time-step _dt_ to a time step in real time **dt** , use this formula:

* **dt** = {_dt_ * L_free_stream} / {_Mach_free_stream_ * sqrt(_gamma_ * **R_gas** * **T_free_stream**)}$

To transform the non-dimensionalized length _dx_ of the mesh to real dimensions **dx**, use this formula:

* **dx** = _dx_ * **L_free_stream**

## Examples
### Example 1
Suppose you want to simulate flow past a circular cylinder with diameter **dx** = 2 meters. However, in the mesh the diameter is _dx_ = 0.1 . Then, set 
**L_free_stream** = {**dx**} / {_dx_} = {2 meters} / {0.1} = 20 meters

### Example 2
Suppose you are using a time-step in the input file of _dt_ = 0.01. Suppose L_free_stream = 2 meters, _Mach_free_stream_ = 0.3, _gamma_ = 1.4, **R_gas** = 286.9 Joules/(Kg*Kelvin), **T_free_stream** = 300 Kelvin. 

Suppose the simulation ran for 1e6 time-steps, to calculate the total simulation time, you would calculate the real time-step and multiply by the number of time-steps. From the definition of **dt** above, 

**dt** = {0.01 * (2 meters)} / {0.3 * sqrt(1.4 * (286.9 Joules/(Kg*Kelvin)) * (300 Kelvin) )} = 1.92052e-4 seconds

and the total simulation time was

**t** = _number_of_timesteps_ * **dt** = 1e6 * 1.92052e-4 seconds = 1.92052e2 seconds