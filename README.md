# Hodgkin–Huxley Neuron Model Simulation (MATLAB)

A MATLAB numerical simulation and biophysical analysis of the **Hodgkin–Huxley** single-compartment neuron model, exploring action potential generation, ion channel gating kinetics ($`m, n, h`$), excitability thresholds, refractory periods, and responses to diverse current injection protocols.

## Theoretical Foundations & Model Parameters
* **Nernst Equilibrium Potentials:** Computed at physiological temperature ($`T = 310\text{ K}`$) for $`K^+`$ ($`E_K = -58.9\text{ mV}`$) and $`Na^+`$ ($`E_{Na} = 56.1\text{ mV}`$).
* **Governing Equations:**

```math
I = C_m \frac{dV_m}{dt} + \bar{g}_K n^4 (V_m - V_K) + \bar{g}_{Na} m^3 h (V_m - V_{Na}) + \bar{g}_L (V_m - V_L)
```

* **Standard Simulation Parameters:** $`C_m = 1\ \mu\text{F/cm}^2`$, $`\bar{g}_{Na} = 120\text{ mS/cm}^2`$, $`\bar{g}_K = 36\text{ mS/cm}^2`$, $`\bar{g}_L = 0.3\text{ mS/cm}^2`$, $`V_{Na} = 115\text{ mV}`$, $`V_K = -12\text{ mV}`$, $`V_L = 10.6\text{ mV}`$, integrated via Euler's method ($`\Delta t = 0.01\text{ ms}`$) and `ode45`.

## Simulation Experiments & Key Results

### 1. Voltage-Dependent Gating Variables ($`m, n, h`$)
* Solved the gating differential equations across membrane potentials from $`-70\text{ mV}`$ to $`+20\text{ mV}`$ using `ode45` to visualize steady-state activation ($`m, n`$) and inactivation ($`h`$) curves.

### 2. Single Action Potential (Step Current)
* Determined the minimum step current threshold for generating a single action potential ($`\approx 3.7\text{–}3.8\ \mu\text{A/cm}^2`$) and plotted the synchronized dynamics of $`V_m, m, n,`$ and $`h`$ over $`50\text{ ms}`$.

### 3. Tonic Firing & Refractory Periods
* Identified firing regimes: two consecutive spikes at $`6\ \mu\text{A/cm}^2`$ and sustained **tonic spiking** at $`\ge 6.3\ \mu\text{A/cm}^2`$ (simulated at $`8\ \mu\text{A/cm}^2`$).
* Quantified the neuron's refractory periods from the spike waveform:
  * **Absolute Refractory Period:** $`1.59\text{ ms}`$
  * **Relative Refractory Period:** $`4.70\text{ ms}`$

### 4. Ramp Input Response
* Applied a linearly increasing ramp current ($`\text{slope} = 0.2\ \mu\text{A/cm}^2/\text{ms}`$ over $`150\text{ ms}`$), demonstrating delayed spike initiation followed by repetitive firing as the current crosses threshold.

### 5. Post-Inhibitory Rebound Spikes
* Applied hyperpolarizing current pulses ($`-5\ \mu\text{A/cm}^2`$ at $`100\text{–}110\text{ ms}`$, $`250\text{–}260\text{ ms}`$, and $`400\text{–}410\text{ ms}`$ over $`500\text{ ms}`$), reproducing **rebound action potentials** triggered upon pulse termination due to sodium channel de-inactivation.

### 6. Multi-Step Pulse Probing (Threshold Recovery)
* Delivered an initial depolarizing pulse ($`6\ \mu\text{A/cm}^2`$) followed by progressively stronger short test pulses ($`5.8`$ to $`40\ \mu\text{A/cm}^2`$) to demonstrate elevated firing thresholds during the relative refractory period.

## Repository Structure
* `Report.mlx` — MATLAB Live Script containing all numerical simulations and plots.
* `Report_810101502_5.pdf` — Complete technical report with biophysical derivations, MATLAB code, and simulation figures.

## Tools
* **MATLAB** (`ode45`, Euler numerical integration)
````[cite: 379, 380, 381, 382, 383, 384, 385, 386, 387, 388, 389, 390, 391, 392, 393, 394, 395, 396, 397, 398, 399, 400]
