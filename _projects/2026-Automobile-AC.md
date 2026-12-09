---
title: Automobile Air Conditioning Refrigerant Conversion
description: Thermodynamic conversion of an automotive's vapor compression cycle from R-134a to R-1234yf.
technologies: 
- Refrigeration Cycle Analysis 
- Interpolation 
- Thermodynamics
image: /assets/images/ac-cycle.png
imagealt: Diagram depicting the vapor-compression cycle used by the automobile's air conditioning system
featured: true
---

## Objective and System Description
Redesign an automotive's vapor compression air conditioning system from one relying on R-134a to R-1234yf. 

Parameters:
- Evaporator cooling capacity (Q̇<sub>e</sub>): 6.50 kW
- Evaporator saturation temperature (T<sub>e</sub>): 5 °C
- Condenser saturation temperature (T<sub>c</sub>): 50 °C 
- Compressor isentropic efficiency (η<sub>c</sub>): 0.75
- Expansion device: Isenthalpic throttling valve (h<sub>4</sub> = h<sub>3</sub>)
- Assumptions: Steady-state cycle, negligible pressure drops across heat exchangers and connecting lines, and negligible changes in kinetic and potential energy.


## Operating Pressures and State Properties
Evaporator pressure at 5 °C:  P<sub>1</sub> = P<sub>4</sub> = 3.73075 bar abs

Condenser pressure at 50 °C:  P<sub>2</sub> = P<sub>3</sub> = 13.023 bar abs

Condenser pressure ratio: r<sub>p</sub> = P<sub>2</sub> / P<sub>1</sub> = 13.023 bar / 3.73075 bar = 3.49

3.64-3.49 / 3.64 = 0.041 percent difference

State 1: P<sub>1</sub> = 3.731 bar abs, h<sub>1</sub> = 366.52 kJ/kg, s<sub>1</sub> = 1.5987 kJ/(kg·K), v<sub>1</sub> = 0.048235 m³/kg
State 3: P<sub>3</sub> = 13.023 bar abs, h<sub>3</sub> = 269.85 kJ/kg
State 4 Interpolation: h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg, h<sub>f</sub> = 206.51 kJ/kg, and h<sub>g</sub> = 366.52 kJ/kg so:
x<sub>4</sub> = (269.85 − 206.51) / (366.52 − 206.51) = 63.34 / 160.01 = 0.396
State 2s Phase check and Interpolation: Checking the saturation table at 50 °C: s<sub>g</sub> = 1.6092 kJ/(kg·K). The 13 bar superheated table starts at s = 1.6090 kJ/(kg·K) at 50 °C. We know s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K) which is less than s<sub>g</sub>, so State 2s does not lie within the superheated region.
- s<sub>f</sub> = 1.2312 kJ/(kg·K)
- s<sub>g</sub> = 1.6092 kJ/(kg·K)
- x<sub>2s</sub> = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.3675 / 0.3780 = 0.9722
- h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub>(h<sub>g</sub> − h<sub>f</sub>) = 269.85 + 0.9722(391.98 − 269.85) = 388.59 kJ/kg

State Summary Table: 

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|  --- |  --- |  ---  |  ---  |  ---  |  ---  |  ---  |
| 1 | Saturated vapor, compressor inlet | 3.731 | 5.0 | 366.52 | 1.5987 | 0.048235 |
| 2s | Isentropic compressor outlet (x<sub>2s</sub> = 0.972) | 13.023 | 50.0 | 388.59 | 1.5987 | – |
| 2 | Actual compressor outlet (superheated) | 13.023 | ~53.1 | 395.95 | – | – |
| 3 | Saturated liquid, condenser outlet | 13.023 | 50.0 | 269.85 | 1.2312 | 0.001010 |
| 4 | Expansion-valve outlet (x<sub>4</sub> = 0.396) | 3.731 | 5.0 | 269.85 | – | – |


## R-1234yf Performance Calculations
1. Refrigeration effect per unit mass: 
- q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 kJ/kg − 269.85 kJ/kg = 96.67 kJ/kg
2. Required refrigerant mass flow rate:
- ṁ<sub>yf</sub> = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 kW / 96.67 kJ/kg = 0.06724 kg/s
3. Compressor Power input:
- Ẇ<sub>c</sub> = ṁ<sub>yf</sub>(h<sub>2</sub> − h<sub>1</sub>) = (0.06724 kg/s)(395.95 kJ/kg − 366.52 kJ/kg) = 1.98 kW
4. Cooling Coefficient of Performance:
- COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 kW / 1.98 kW = 3.28
5. Condenser heat-rejection rate:
- Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 kW + 1.98 kW = 8.48 kW
6. Compresser inlet volumetric flow rate:
- V̇<sub>1</sub> = ṁ<sub>yf</sub>v<sub>1</sub> = (0.06724 kg/s)(0.048235 m³/kg) = 0.003243 m³/s


## Baseline Comparison ofr R-134a and R-1234yf
| Quantity | R-134a Baseline | R-1234yf Redesign | Absolute Change | Percent Change |
|  --- |  ---  |  ---  |  ---  |  ---  |
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +0.105 bar | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −0.166 bar | −1.3% |
| Compressor pressure ratio | 3.64 | 3.49 | −0.15 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −32.53 kJ/kg | −25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +0.01693 kg/s | +33.7% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.95 | +109.73 kJ/kg | +38.3% |
| Compressor power (kW) | 1.79 | 1.98 | +0.19 kW | +10.6% |
| Cooling COP | 3.63 | 3.28 | −0.35 | −9.6% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +0.19 kW | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +1.49 m³/h | +14.6% |


## Discussion of Results
Switching from R-134a to R-1234yf leads to a variety of changes within the automobile's refrigeration cycle. This change increases the required mass flow rate by 33.7%, the inlet volumetric flow rate by 14.6%, and the compressor power by the same 14.6%.
The 0.19 kW increase in compressor power is seen in the increases in the compressor power, and condensor heat rejection, of 10.6% and 2.3% respectively.
Meanwhile, the cooling COP will drop by 9.6%, from 3.63 to 3.28 as more shaft power is required to attain the 6.5 kW cooling effect with R-1234yf.