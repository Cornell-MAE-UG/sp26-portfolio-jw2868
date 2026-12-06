---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies: [Goodnotes]
image: /assets/images/Automobile Airconditioning System.jpg
---

For ENGRD 2210, we were tasked to calculate the changes that are made with an automobile air-conditioning system that is to be redesigned to use R-1234yf instead of R-134a.
The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. First, we are given a complete R-134a baseline. I then will then use the supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system. 

[Download Full Calculation & Interpolation Report (PDF)]({{ "/assets/files/engrd2210-r1234yf-report.pdf" | relative_url }})

### 1. R-1234yf Operating Pressures & Pressure Ratio

Using the R-1234yf saturation tables at the evaporator and condenser temperatures:
* **Evaporator Pressure (P₁):** 3.73 bar (abs.) 
* **Condenser Pressure (P₂):** 13.02 bar (abs.) 
* **Absolute Pressure Ratio (P₂ / P₁):** 13.02 bar / 3.73 bar = **3.49**

---

### 2. R-1234yf Thermodynamic State Table

| State | Location | P (bar) | T (°C) / Phase | h (kJ/kg) | 
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **1** | Compressor Inlet | 3.73 | 5.0°C (Sat. vapor) | 366.52 |
| **2s** | Isentropic Comp. Exit | 13.02 | Superheated vapor | 388.59 | 
| **2** | Actual Comp. Exit | 13.02 | Superheated vapor | 395.94 |
| **3** | Condenser Exit | 13.02 | 50.0°C (Sat. liquid) | 269.85 |
| **4** | Evaporator Inlet | 3.73 | 5.0°C (Two-phase, x = 0.396) | 269.85 |

*(Insert your linear interpolation steps for h₂s and any saturated properties right below this table, or embed a clean image/PDF of your worked steps.)*

---

### 3. R-1234yf Performance Calculations

* **Specific Cooling Capacity (qₑ):** qₑ = h₁ − h₄ = **96.67 kJ/kg**
* **Mass Flow Rate (ṁ):** ṁ = Q̇ₑ / qₑ = **0.0672 kg/s**
* **Compressor Power (Ẇc):** Ẇc = ṁ(h₂ − h₁) = **1.98 kW**
* **Cooling COP:** COP = Q̇ₑ / Ẇc = **3.29**
* **Condenser Heat Rejection (Q̇c):** Q̇c = Q̇ₑ + Ẇc = **8.48 kW**
* **Compressor Inlet Volume Flow (V̇₁):** V̇₁ = ṁ · v₁ · 3600 = **11.67 m³/h**

*(Swap in the full substituted numbers with units for each line above so the grader can verify every step.)*

---

### 4. R-134a vs. R-1234yf Performance Comparison

| Quantity | Units | R-134a (Baseline) | R-1234yf | % Change |
| :--- | :---: | :---: | :---: | :---: |
| Evaporator pressure (abs.) | bar | 3.626 | 3.73 | +2.9% |
| Condenser pressure (abs.) | bar | 13.189 | 13.02 | -1.3% |
| Refrigeration effect (qₑ) | kJ/kg | 129.20 | 96.67 | -25.2% |
| Refrigerant mass flow rate (ṁ) | kg/s | 0.05031 | 0.0672 | +33.6% |
| Compressor discharge enthalpy (h₂) | kJ/kg | 286.22 | 395.94 | —* |
| Compressor power (Ẇc) | kW | 1.79 | 1.98 | +10.5% |
| Cooling COP | — | 3.63 | 3.29 | -9.5% |
| Condenser heat rejection (Q̇c) | kW | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (V̇₁) | m³/h | 10.19 | 11.67 | +14.5% |
| Compressor pressure ratio (P₂/P₁) | — | 3.64 | 3.49 | -4.1% |

*\*Percentage change is omitted for h₂ because R-134a and R-1234yf property tables use different enthalpy reference states.*
