# Discrete-time switched-capacitor low-pass filter

Two inverting switched-capacitor integrators are coupled in a recursive biquad. Both reuse the Phase I OTA. The target is the CT simulated gain and cutoff, rather than a one-to-one replacement of its Sallen–Key resistors.

| Parameter | Value |
| --- | ---: |
| Clock | 100 kHz |
| Feedback capacitors | 10 pF each |
| Input sampling capacitor | 1.201 pF |
| Damping capacitor | 1.238 pF |
| Feedback and interstage sampling capacitors | 849.74 fF each |
| Parallel DC feedback resistors | 1 GΩ each |
| Transmission-gate NMOS / PMOS width | 1 / 2 µm |
| Channel length | 180 nm |

Each phase has a 4.8 µs programmed width; the complementary clocks swing between 0 and 1.8 V.

In the ideal sampled-state model, x[n+1] = (1−d)x[n] + by[n] − au[n], and y[n+1] = y[n] − cx[n], with a = 0.1201, d = 0.1238, b = c = 0.084974. The equivalent charge-transfer resistance is 1/(fs Csw). The calculated transfer function is ac/[(z−1+d)(z−1)+bc], with poles 0.9381 ± j0.058215 inside the unit circle.

## Verification

- Transient: 500 Hz, 10 mV peak centered at 0.9 V, 10 ms stop time, 100 ns maximum step.
- Shooting PSS: 100 kHz beat frequency, 100 output harmonics, 2 ms stabilization.
- PAC: 1 Hz–1 MHz input-frequency sweep, 100 points/decade, maximum sideband index 7; additional input points at 99, 101 and 105 kHz.
- Sideband 0 provides the same-frequency gain; sideband −1 shows conversion to fin − fs.

The final schematic rearrangement preserved electrical connectivity and reproduced the seven measured PAC scalars. The nominal response has 2.86653 dB passband gain, 1390.14 Hz cutoff and −39.2635 dB/decade attenuation from 3 to 10 kHz. The ideal pole calculation is not transistor-level pole extraction.

[Schematic](../../schematics/discrete_time/dt_lpf_schematic.png) · [Testbench](../../testbenches/discrete_time/dt_lpf_testbench.png) · [Baseband response](../../results/discrete_time/dt_lpf_pac_zoomed.png) · [Aliasing](../../results/discrete_time/dt_lpf_alias_response.png) · [Performance CSV](../../results/discrete_time/performance.csv)
