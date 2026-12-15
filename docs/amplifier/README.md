# Folded-cascode OTA

PMOS differential input, single-ended folded-cascode output and internal bias generation. Supply: 1.8 V; load: 5 pF; nominal temperature: 27 °C.

The design targets were motivated by low-power vibration sensing. Channel lengths of the folded PMOS devices, NMOS cascodes and sinks were increased from 0.30 µm to 0.70 µm; the input pair retained 0.30 µm.

- [Complete schematic](../../schematics/amplifier/folded_cascode_ota.png)
- [Bias network](../../schematics/amplifier/bias_network.png)
- [Testbenches](../../testbenches/amplifier/)
- [Before/after performance](../../results/amplifier/performance.csv)

Gain increased from 48.35 to 54.03 dB and current fell from 25.34 to 22.90 µA. Unity-feedback STB gives 88.38° phase margin under the original load. Gain and positive PSRR remain below the self-imposed 60 dB targets. The input-noise value is estimated from integrated output noise using low-frequency gain; offset is nominal, not a mismatch statistic.
