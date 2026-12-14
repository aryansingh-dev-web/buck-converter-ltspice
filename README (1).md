# PWM-Based Adjustable DC-DC Buck Converter with Soft-Start (LTspice)

Design and simulation of an adjustable 12 V step-down (buck) converter in LTspice. A potentiometer sets the PWM duty cycle, a 50 ms ramp provides soft-start, and load sweeps show how an open-loop converter behaves under changing demand.

*Project-Based Learning, Electronic Devices and Circuits (24B11EC211), Semester 3 | Jaypee Institute of Information Technology, Noida*
*Group project with Divyam Jain, Mohd. Altamash and Adityaveer Singh Chauhan.*

> **Scope:** simulation only. No hardware was built or tested. Efficiency figures cover the simulated power stage only and exclude the control supply and the behavioural gate source.

![Schematic](images/01_schematic.jpg)

## Design

| Component | Value / model | Purpose |
|---|---|---|
| DC supply | 12 V | Power-stage input |
| MOSFET | IRFZ44N | High-side switch |
| Diode | 1N5819 | Freewheeling path |
| Inductor | 470 µH | Energy storage |
| Capacitor | 220 µF | Output filtering |
| Gate resistor | 10 Ω | Limits gate charging current |
| Load | 100 Ω (swept 50 Ω to 1 kΩ) | Output demand |
| Control supply + potentiometer | 5 V, 10 kΩ | Duty-cycle adjustment |

- **PWM:** 25 kHz (40 µs period) from a behavioural voltage source, referenced to the MOSFET source.
- **Duty cycle:** `D = 0.15 + 0.70 × Vwiper / 5`, so the potentiometer sets 15% to 85%.
- **Soft-start:** the duty cycle is multiplied by `min(time/50ms, 1)`, so the output ramps up over the first 50 ms.

## Simulations

| File | Test | Settings |
|---|---|---|
| `buck_basic_1.asc` | Single operating point | P = 0.5, 100 Ω, 100 ms |
| `buck_potentiometer_2.asc` | Potentiometer sweep | P = 0, 0.25, 0.5, 0.75, 1; 100 Ω; 100 ms |
| `buck_load_analysis_3.asc` | Load sweep | P = 0.5; 50, 100, 220, 470, 1000 Ω; 300 ms |

All use transient analysis with a 100 ns maximum timestep. `.step` repeats each run per parameter value and `.meas` directives calculate peak and RMS current, output ripple, input and output power, and efficiency automatically.

To run: open any `.asc` file in LTspice and click **Run**. Results appear in the waveform viewer, and the measurements in **View → SPICE Output Log**.

## Results

### Soft-start (P = 0.5)

The output ramps smoothly to about 7.29 V instead of jumping to its final value.

![Startup](images/02_startup_vin_vout.jpg)

### Gate drive

25 kHz gate PWM switching between 0 V and 10 V, about 20 µs ON per 40 µs cycle at 50% duty.

![Gate PWM](images/03_gate_pwm_25khz.jpg)

### Discontinuous conduction

At the 100 Ω operating point the inductor current falls to zero before the next pulse, so the converter runs in **discontinuous conduction mode (DCM)**. This is why the output (7.29 V) is higher than the ideal continuous-mode prediction of `D × Vin = 6 V`. Output ripple is about 15 mV.

![Inductor current](images/04_inductor_current_dcm.jpg)
![Output ripple](images/05_output_ripple.jpg)

### Output voltage vs potentiometer position (100 Ω load)

| P | Duty (%) | Vout (V) | Peak (mA) | RMS (mA) | Ripple (mV) | Efficiency (%) |
|---|---|---|---|---|---|---|
| 0 | 85 | 10.049 | 244.79 | 107.44 | 16.75 | 97.86 |
| 0.25 | 67.5 | 8.769 | 230.62 | 105.15 | 16.25 | 97.13 |
| 0.5 | 50 | 7.287 | 223.57 | 96.12 | 15.85 | 96.08 |
| 0.75 | 32.5 | 5.696 | 195.28 | 81.98 | 17.28 | 94.50 |
| 1 | 15 | 3.149 | 126.83 | 50.21 | 53.89 | 88.98 |

The output is adjustable from about **3.15 V to 10.05 V**.

![Vout vs potentiometer](images/06_vout_vs_potentiometer.jpg)

### Output voltage vs load (50% duty)

| Load (Ω) | Vout (V) | Peak (mA) | RMS (mA) | Ripple (mV) | Efficiency (%) |
|---|---|---|---|---|---|
| 50 | 5.962 | 274.48 | 141.00 | 17.22 | 93.98 |
| 100 | 7.288 | 223.57 | 95.99 | 15.00 | 96.10 |
| 220 | 8.828 | 185.62 | 58.33 | 11.02 | 97.73 |
| 470 | 10.114 | 178.40 | 33.60 | 6.80 | 98.66 |
| 1000 | 10.877 | 168.32 | 18.67 | 4.30 | **98.85** |

![Vout vs load](images/07_vout_vs_load.jpg)

## Key findings

- Output voltage is adjustable by duty cycle, with soft-start limiting the startup ramp.
- Efficiency rises from about 94% at 50 Ω to **98.85% at 1 kΩ** as the load current falls.
- With the duty cycle fixed, the output changes from 5.96 V to 10.88 V as the load changes. The converter is **open-loop**, so it does not hold a constant output.

## Limitations and future work

- Open-loop control: no output-voltage feedback.
- The gate driver is a behavioural source, not a real driver circuit.
- Simulation only, with no parasitic losses or hardware validation.
- Next steps: add feedback control (voltage-mode PWM controller), model realistic parasitics, and build and test on hardware.

## Files

- `buck_basic_1.asc`, `buck_potentiometer_2.asc`, `buck_load_analysis_3.asc`: LTspice simulation files
- `images/`: schematic and waveform screenshots
- `Project_Report.pdf`: full project report
