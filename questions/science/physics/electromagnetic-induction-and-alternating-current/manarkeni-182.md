---
choices:
  - "ϕ=32.5°, Capacitive, I₀​=2A"
  - "ϕ=-30°, Inductive, I_0​=2.7A"
  - "ϕ=-55.5°, Capacitive, I₀​=4.4A"
answers:
  - "ϕ=57.2°, Inductive, I₀​=2.7A"
tags:
  - "manarkeni"
---
An LCR circuit consists of a resistor (R), an inductor (L), and a capacitor (C) in series connected to an alternating current source of peak voltage V₀​=100V and frequency f=50Hz. The resistance R is 20Ω, the inductance L is 0.2H, and the capacitance C is 100μF. Calculate the phase angle between the current and the voltage in the circuit, and determine the nature of the circuit (capacitive or inductive). Also, calculate the peak current in the circuit.

---
To calculate the phase angle (ϕ) between the current and the voltage in an LCR circuit, and to determine the nature of the circuit (whether it is capacitive or inductive), we need to first calculate the inductive reactance (X_L​) and the capacitive reactance (X_C​), and then use these to find the phase angle.The formulas for X_L​ and X_C​ are:X_L = 2πfL = 2π*50*0.2 = 62.83 ΩX_C = 1/(2πfC) = 1/(2π*50*100*10⁻⁶) = 31.83 ΩTherefore, the nature of the circuit is inductive, as X_L​ > X_C​.Now, phase angle is calculated as, ϕ = tan⁻¹(X_L-X_C / R) = tan⁻¹(62.83-31.83 / 20) = 57.17°∼57.2°.Finally, the peak current (I₀​) in the circuit can be calculated using Ohm's law for AC circuits, where the impedance Z is given by:Z = √(R² + (X_L-X_C)²) = 36.89 ΩTherefore, I₀ = V0 / Z = 100 / 36.89 = 2.7 A.
