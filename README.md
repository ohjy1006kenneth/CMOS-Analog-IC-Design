# CMOS Analog IC Design

A low-power CMOS analog signal-processing design for vibration sensing and machine condition monitoring. A custom folded-cascode OTA is reused in two alternative low-pass filter implementations to amplify sensor signals and suppress high-frequency interference.

## Folded-Cascode OTA

A PMOS-input, single-ended operational transconductance amplifier with integrated bias generation, designed for high gain, stable feedback and low power consumption.

![Folded-cascode OTA schematic](schematics/amplifier/folded_cascode_ota.png)

**54.03 dB** open-loop gain · **2.69 MHz** unity-gain bandwidth · **41.22 µW** DC power

## Continuous-Time Filter

A second-order Sallen–Key active-RC low-pass filter that uses the custom OTA to condition low-frequency vibration signals with a Butterworth-based response.

<table>
  <tr>
    <th width="50%">Circuit schematic</th>
    <th width="50%">Frequency response</th>
  </tr>
  <tr>
    <td><a href="schematics/continuous_time/ct_lpf_schematic.png"><img src="schematics/continuous_time/ct_lpf_schematic.png" alt="CT circuit schematic" width="100%"></a></td>
    <td><a href="results/continuous_time/ct_lpf_ac_results.png"><img src="results/continuous_time/ct_lpf_ac_results.png" alt="CT AC response" width="100%"></a></td>
  </tr>
</table>

**3.01 dB** passband gain · **1.395 kHz** cutoff frequency · **−39.95 dB/dec** roll-off

## Discrete-Time Filter

A second-order switched-capacitor biquad using two coupled OTA integrators and CMOS transmission gates. A 100 kHz two-phase clock controls charge transfer to achieve a response closely matching the continuous-time filter.

<table>
  <tr>
    <th width="50%">Circuit schematic</th>
    <th width="50%">Frequency response</th>
  </tr>
  <tr>
    <td><a href="schematics/discrete_time/dt_lpf_schematic.png"><img src="schematics/discrete_time/dt_lpf_schematic.png" alt="DT circuit schematic" width="100%"></a></td>
    <td><a href="results/discrete_time/dt_lpf_pac_zoomed.png"><img src="results/discrete_time/dt_lpf_pac_zoomed.png" alt="DT PAC response" width="100%"></a></td>
  </tr>
</table>

**2.87 dB** passband gain · **1.390 kHz** cutoff frequency · **−39.26 dB/dec** roll-off

Both filters achieve a cutoff near 1.4 kHz, with a mismatch of only **0.346%** and approximately **−40 dB/decade** roll-off. All results are from nominal transistor-level simulations.

## Repository Structure

| Folder | Contents |
| --- | --- |
| [cadence/](cadence/) | Native circuit designs and editable simulation setups |
| [schematics/](schematics/) | Circuit diagrams and transistor-level schematics |
| [testbenches/](testbenches/) | Simulation testbench screenshots |
| [results/](results/) | Simulation plots and numerical performance data |
| `Report.pdf` | Complete technical report (PDF, to be uploaded at the repository root) |

**Design tools:** Cadence Virtuoso, Spectre, GPDK045.
