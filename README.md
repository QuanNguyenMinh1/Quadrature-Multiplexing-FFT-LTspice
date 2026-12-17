# Quadrature Multiplexing System Simulation & FFT Spectral Analysis

Analytical derivation and LTspice simulation of a Quadrature Multiplexing (QM) communication system using dual orthogonal carriers ($15\text{ kHz}$ $\sin/\cos$) and a $5\text{ kHz}$ pilot tone.

## Overview
This course project (**Signals and Systems, HCMUT**) investigates how baseband signals are multiplexed onto orthogonal carriers in the frequency domain and verifies the theoretical spectrum against circuit-level simulation in LTspice.

### Key Highlights
- **Theoretical Spectral Analysis:** Derived the complete frequency-domain spectrum $Y(\omega)$ using Fourier Transform and Euler's identities, mathematically predicting 9 discrete frequency components ($5\text{–}20\text{ kHz}$) and their exact peak amplitudes.
- **LTspice Simulation:** Built the end-to-end schematic using multipliers (`MULT`) and adders (`SUM3`) from `ADI.lib` and executed transient analysis (`.tran 0 10m 0 0.5u`).
- **FFT Verification:** Extracted RMS values from LTspice FFT plots and converted them to peak amplitudes ($\times\sqrt{2}$), achieving exact agreement with theoretical calculations across all 9 spectral lines.

## Simulation Schematic & FFT Spectrum
- **Schematic:**
  ![Quadrature Multiplexing Schematic](results/schematic.png)
- **FFT Spectrum (9 discrete peaks from 5 kHz to 20 kHz):**
  ![FFT Spectrum of V(y)](results/spectrum.png)

## Results Summary
| Frequency (kHz) | 5 | 10 | 11 | 13 | 14 | 16 | 17 | 19 | 20 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Theoretical Peak (V)** | 1.59 | 0.65 | 0.80 | 0.70 | 0.50 | 0.50 | 0.70 | 0.80 | 0.65 |
| **Simulated RMS (V)** | 1.124 | 0.460 | 0.566 | 0.495 | 0.354 | 0.354 | 0.495 | 0.566 | 0.460 |
| **Converted Peak (V)** | 1.59 | 0.65 | 0.80 | 0.70 | 0.50 | 0.50 | 0.70 | 0.80 | 0.65 |

## Repository Structure
```text
Quadrature-Multiplexing-FFT-LTspice/
├── docs/
│   └── Quadrature_Multiplexing_FFT_Report.pdf                # Full project report (Vietnamese)
├── results/
│   ├── quadrature_multiplexing.asc                           # LTspice schematic source file
│   ├── schematic.png                                         # Circuit schematic screenshot
│   └── spectrum.png                                          # FFT spectral plot screenshot
├── LICENSE
└── README.md
```

## How to Run the Simulation
1. Open `results/quadrature_multiplexing.asc` in **LTspice**.
2. Ensure `ADI.lib` is available in your LTspice library path (`.lib ADI.lib`).
3. Click **Run** to execute the transient simulation (`.tran 0 10m 0 0.5u`).
4. Plot the output node `V(y)`, then select **View → FFT → V(y)** to inspect the frequency spectrum.
5. Set the vertical axis to **Linear** and horizontal range to **0 Hz – 25 kHz** (tick: 1 kHz) to verify the 9 spectral peaks.

## Connection to My Embedded Systems Work
This course project built the frequency-domain intuition—Fourier analysis, FFT verification, and LTspice simulation—that complements my hands-on embedded project [EE4053_EmbeddedSystemDesign](https://github.com/QuanNguyenMinh1/EE4053_EmbeddedSystemDesign) (STM32F103C8T6, FreeRTOS, 100 Hz PID/Odometry control loop, and custom 2-layer PCB).

While the two projects are standalone, the same spectral and sampling mindset directly informs how I reason about real-time hardware design:
- **Sampling & Anti-Aliasing (Nyquist–Shannon):** Choosing a deterministic $10\text{ ms}$ ($100\text{ Hz}$) motor control loop and $1\text{ kHz}$ PWM switching frequency relative to system bandwidth.
- **Noise Filtering & Isolation:** Applying 8-sample ADC moving-average filtering with anti-ghosting for the KY-023 joystick and isolating $12\text{ V}$ MOSFET power stages via EL817 optocouplers.
- **Theory-to-Hardware Workflow:** Moving systematically from mathematical modeling and simulation (Fourier/FFT & LTspice) to real-time firmware and PCB implementation.

## Tools & Skills
`LTspice` | `Fast Fourier Transform (FFT)` | `Fourier Analysis` | `Signal Processing` | `Analog Circuit Simulation`