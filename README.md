# CMOS Analog IC Design

Low-power folded-cascode OTA and second-order continuous-time and switched-capacitor filters for vibration-sensor signal conditioning.

**Purdue University · ECE 51214 · Fall 2026**  
Cadence Virtuoso · Spectre · GPDK045 · 1.8 V

## Performance at a glance

| Folded-cascode OTA | Optimized simulation |
| --- | ---: |
| Open-loop gain | 54.03 dB |
| Unity-gain bandwidth | 2.689 MHz |
| Phase margin | 88.38° |
| Quiescent current | 22.90 µA |
| DC power | 41.22 µW |
| CMRR / positive PSRR | 80.09 / 54.19 dB |

| Low-pass filter | Continuous-time | Discrete-time |
| --- | ---: | ---: |
| Architecture | Sallen–Key | Coupled-integrator SC biquad |
| Passband gain | 3.00569 dB | 2.86653 dB |
| −3 dB cutoff | 1394.97 Hz | 1390.14 Hz |
| Unity-gain frequency | 1396.11 Hz | 1367.89 Hz |
| Roll-off (3–10 kHz) | −39.949 dB/dec | −39.2635 dB/dec |

The filters reuse the same internally biased OTA and achieve a cutoff mismatch of **0.346%**. Both ideal transfer functions have complex-conjugate poles. Results are nominal transistor-level Spectre simulations, not fabricated-silicon measurements.

## 1. Folded-cascode OTA

A PMOS-input, single-ended folded-cascode OTA with an internal resistor-fed bias network. Channel-length optimization increased gain by 5.68 dB while reducing quiescent power by approximately 9.6%.

![Folded-cascode OTA schematic](schematics/amplifier/folded_cascode_ota.png)

[Design notes](docs/amplifier/) · [Schematics](schematics/amplifier/) · [Testbenches](testbenches/amplifier/) · [Results](results/amplifier/)

## 2. Continuous-time active-RC filter

A second-order Sallen–Key low-pass filter with a 1.6 kHz nominal design target, equal 5 MΩ resistors and 20 pF capacitors, and noninverting feedback. The actual cutoff is approximately 1.395 kHz.

![CT gain and phase](results/continuous_time/ct_lpf_ac_results.png)

[Design notes](docs/continuous_time/) · [Schematic](schematics/continuous_time/ct_lpf_schematic.png) · [Testbench](testbenches/continuous_time/) · [Results](results/continuous_time/)

## 3. Discrete-time switched-capacitor filter

A second-order recursive biquad using two OTA integrators, ten CMOS transmission gates, 10 pF feedback capacitors and a 100 kHz non-overlapping clock. Capacitor ratios are derived by mapping a Butterworth pole pair to the z-plane using the simulated CT cutoff and gain as targets.

![DT filter schematic](schematics/discrete_time/dt_lpf_schematic.png)

![DT baseband gain and phase](results/discrete_time/dt_lpf_pac_zoomed.png)

Periodic steady-state and periodic AC analyses characterize the same-frequency response and alias conversion near the clock frequency. A 99 or 101 kHz input converts to a 1 kHz component, demonstrating why pre-sampling interference rejection matters.

[Design notes](docs/discrete_time/) · [Schematics](schematics/discrete_time/) · [Testbench](testbenches/discrete_time/) · [Results](results/discrete_time/)

## Repository structure

| Directory | Contents |
| --- | --- |
| [cadence/](cadence/) | Native OpenAccess library: amplifier, filters, switch and testbenches |
| [schematics/](schematics/) | Original circuit screenshots |
| [testbenches/](testbenches/) | Original simulation setup screenshots |
| [results/](results/) | Original waveforms, scalar results and CSV performance summaries |
| [docs/](docs/) | Design documentation and report collection |

## Reproducing the simulations

Use Cadence Virtuoso with Spectre and a separately authorized GPDK045 installation. Map the `Project` logical library to the absolute path of this repository's `cadence/` directory in your local cds.lib. Keep the OpenAccess cell directories together; moving them independently may break references. Check the library mappings and ADE settings before running simulations. Raw PSF output, PDK files and course slides are not distributed here.

## Scope and limitations

The ADXL335 motivates the vibration-sensing frequency range; ideal voltage sources represent the sensor in simulation. The complete sensor interface, process corners, mismatch and fabricated silicon have not been characterized. Filter power and filter noise were not measured. Pole locations are ideal analytical predictions, and the roll-off is measured only over the stated frequency interval.

Author: Juyoung Oh.
