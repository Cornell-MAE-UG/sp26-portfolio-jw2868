---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies: [Goodnotes]
image: /assets/images/Automobile Airconditioning System.png
---

For ENGRD 2210, I was tasked to calculate the changes that are made with an automobile air-conditioning system that is to be redesigned to use R-1234yf instead of R-134a.
The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. First, we are given a complete R-134a baseline. I then will then use the supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system. 

Using the R-1234yf saturation tables at the evaporator and condenser temperatures:
* **Evaporator Pressure (P₁):** 3.73 bar (abs.) 
* **Condenser Pressure (P₂):** 13.02 bar (abs.) 
* **Absolute Pressure Ratio (P₂ / P₁):** 13.02 bar / 3.73 bar = **3.49**

R-1234yf Thermodynamic State Table

| State | Location | P (bar) | T (°C) / Phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **1** | Compressor Inlet | 3.73 | 5.0°C (Sat. vapor) | 366.52 | 1.5987 | 0.0482 |
| **2s** | Isentropic Comp. Exit | 13.02 | Superheated vapor | 388.59 | 1.5987 | — |
| **2** | Actual Comp. Exit | 13.02 | Superheated vapor | 395.94 | — | — |
| **3** | Condenser Exit | 13.02 | 50.0°C (Sat. liquid) | 269.85 | — | — |
| **4** | Evaporator Inlet | 3.73 | 5.0°C (Two-phase, x = 0.396) | 269.85 | — | — |

![Calculation of State Table]({{ "/assets/images/State Table Calculation Portfolio.png" | relative_url }})

R-1234yf Performance Calculations

* **Specific Cooling Capacity (qₑ):** qₑ = h₁ − h₄ = 366.52 - 269.85 = **96.67 kJ/kg**
* **Mass Flow Rate (ṁ):** ṁ = Q̇ₑ / qₑ = 6.5 / 96.67 = **0.0672 kg/s**
* **Compressor Power (Ẇc):** Ẇc = ṁ(h₂ − h₁) = 0.0672(388.59 - 366.52) = **1.98 kW**
* **Cooling COP:** COP = Q̇ₑ / Ẇc = 6.5 / 1.98 = **3.29**
* **Condenser Heat Rejection (Q̇c):** Q̇c = Q̇ₑ + Ẇc = 6.5 + 1.98 = **8.48 kW**
* **Compressor Inlet Volume Flow (V̇₁):** V̇₁ = ṁ · v₁ · 3600 = 0.0672 · 0.0482 · 3600 = **11.67 m³/h**

![Calculation of State Table]({{ "/assets/images/R-1234yf calculations.png" | relative_url }})

R-134a vs. R-1234yf Performance Comparison

| Quantity | Units | R-134a (Baseline) | R-1234yf | % Change |
| :--- | :---: | :---: | :---: | :---: |
| Evaporator pressure (abs.) | bar | 3.626 | 3.73 | +2.9% |
| Condenser pressure (abs.) | bar | 13.189 | 13.02 | -1.3% |
| Refrigeration effect (qₑ) | kJ/kg | 129.20 | 96.67 | -25.2% |
| Refrigerant mass flow rate (ṁ) | kg/s | 0.05031 | 0.0672 | +33.6% |
| Compressor power (Ẇc) | kW | 1.79 | 1.98 | +10.5% |
| Cooling COP | — | 3.63 | 3.29 | -9.5% |
| Condenser heat rejection (Q̇c) | kW | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (V̇₁) | m³/h | 10.19 | 11.67 | +14.5% |
| Compressor pressure ratio (P₂/P₁) | — | 3.64 | 3.49 | -4.1% |

![Calculation of State Table]({{ "/assets/images/Portfolio R-1234yf comparison.png" | relative_url }})

Engineering Discussion: System Conversion Requirements

In order to make the switch from a baseline of R-134a to R-1234yf, there must be a sacrifice of coefficient of performance (COP) for cooling, which meant an increase in compressor power required. The refrigeration effect also decreases by 25.2% when switching to the R-1234yf, which is very significant. Along with that, the flow rate also increases by 14.5%. However, they operate relatively similar pressure wise in both the evaporator and condensor with only minor changes in percents.