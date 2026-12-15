# Continuous-time active-RC low-pass filter

The Sallen–Key topology uses the Phase I OTA with R1 = R2 = 5 MΩ, C1 = C2 = 20 pF, Rf = 58.6 kΩ, Rg = 100 kΩ, VDD = 1.8 V and VREF = 0.9 V. External load: 5 pF.

The ideal noninverting gain is K = 1 + Rf/Rg = 1.586. For equal R and C:

H(s) = K / [(sRC)^2 + (3 − K)sRC + 1].

The nominal pole frequency is 1591.55 Hz and Q ≈ 0.7072. The calculated poles are −7070 ± j7072 s⁻¹. The actual AC response differs from the ideal model, with 3.00569 dB passband gain, 1394.97 Hz cutoff, and −39.949 dB/decade roll-off from 3 to 10 kHz.

Spectre AC: 1 Hz–100 MHz, logarithmic 100 points/decade, unit AC excitation about 0.9 V. Cutoff is the first falling crossing 3 dB below the 1 Hz gain. The higher-frequency notch and recovery limit the range over which a two-pole model applies.

[Schematic](../../schematics/continuous_time/ct_lpf_schematic.png) · [Testbench](../../testbenches/continuous_time/ct_lpf_testbench.png) · [Response](../../results/continuous_time/ct_lpf_ac_results.png) · [Performance CSV](../../results/continuous_time/performance.csv)
