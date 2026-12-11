# exp_2_mode_characteristics_of_reflex_klystron_oscillator

# Experiment 2 — Mode Characteristics of Reflex Klystron

---

## Aim

To study the mode characteristics of a reflex klystron and hence determine the mode number, transit time, electronic tuning range (ETR) and electronic tuning sensitivity (ETS).

## Equipment and Components

1. Klystron power supply MTI KP 503
2. Klystron tube / 2K25
3. Isolator MTI/NVIS-204
4. Frequency meter MTI/NVIS-205A
5. Variable attenuator MTI/NVIS-206
6. Detector mount MTI/NVIS-209
7. Waveguide stands MTI/NVIS
8. VSWR meter MTI VS 501/NVIS
9. Cathode ray oscilloscope Scientech-801C

## Experimental Setup

<img width="870" height="295" alt="Experimental Setup" src="https://github.com/user-attachments/assets/9a3dedfa-312f-4f45-ab30-f3a8f4bd1639" />

<img width="701" height="292" alt="Reflex Klystron Setup" src="https://github.com/user-attachments/assets/7d3952ea-2bb0-43d7-b35c-2a6ffff002c7" />

---

## Theory

The reflex klystron is a microwave tube used as a microwave source. It works on the principle of **velocity modulation**, where the velocity of electrons is varied to produce microwave power.

Electrons emitted from the cathode are accelerated towards the resonator grids and then enter the repeller space. The repeller is maintained at a negative potential, which slows down the electrons and sends them back towards the resonator cavity.

Due to velocity modulation, electrons travel at different speeds and form groups called **electron bunches**. When these bunches return through the resonator grids at the correct phase, they transfer energy to the resonator and produce microwave oscillations.

The strongest oscillation occurs when the electron transit time is equal to:

\[
T_0 = \left(n+\frac{3}{4}\right)\frac{1}{f_0}
\]

where:
- \(n\) = Mode index
- \(f_0\) = Resonant frequency
- \(T_0\) = Transit time

### Mechanical and Electronic Tuning

- **Mechanical tuning:** Changes the cavity dimensions and its resonant frequency.
- **Electronic tuning:** Changes the repeller voltage to vary the output frequency. The frequency variation with repeller voltage is called electronic tuning sensitivity (ETS).

The electronic tuning range (ETR) is the difference between the two half-power frequencies.

---

## Procedure

1. Connect the components and equipment as shown in the experimental setup.
2. Keep the control knobs of the klystron power supply at the following settings:

   | Control | Setting |
   |---|---|
   | Mode switch | AM |
   | Beam voltage knob | Fully anti-clockwise |
   | Repeller voltage knob | Fully clockwise |
   | Meter switch | Beam current |

3. Rotate the frequency meter slowly to one side.
4. Switch on the klystron power supply, VSWR meter, CRO and cooling fan.
5. Allow the equipment to warm up for 1–2 minutes.
6. Adjust the beam current to approximately 20 mA. It must not exceed 30 mA.
7. Change the meter switch to the repeller voltage position.
8. Adjust the repeller voltage slowly and observe the output power.
9. Use the frequency meter to measure the resonant frequency by observing the dip in output.
10. Adjust the beam voltage and repeller voltage to obtain maximum deflection on the VSWR meter.
11. Rotate the frequency meter slowly and note the frequency at the required setting.
12. Vary the repeller voltage and record the corresponding output power and frequency.
13. Repeat the procedure for different modes.

## Observation

### Operating Parameters

- Beam Voltage (\(V_{\text{beam}}\)) = 280 V
- Beam Current (\(I_{\text{beam}}\)) = 20 mA

### Observation Table

| S.No | Mode Index (\(n\)) | Mode Number (\(N=n+\frac{3}{4}\)) | Repeller Voltage (V) | Output Power (mW) | Resonant Frequency (GHz) | Half-Power Frequencies (GHz) | ETR (MHz) | Voltage Difference (V) | ETS (MHz/V) | Transit Time (ns) |
|---|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| 1 | 1 | 1.75 | -198 | 26.8 | 9.168 | 9.144–9.206 | 62 | 18 | 3.44 | 0.191 |
| 2 | 2 | 2.75 | -140 | 19.8 | 9.173 | 9.141–9.211 | 70 | 15 | 4.67 | 0.300 |
| 3 | 3 | 3.75 | -92 | 11.8 | 9.176 | 9.137–9.216 | 79 | 13 | 6.08 | 0.409 |

### Detailed Point-by-Point Readings for Graph Plotting

#### Mode 1 (N = 1¾)

- Peak Repeller Voltage: -198 V
- Peak Output Power: 26.8 mW

| Repeller Voltage (V) | Output Power (mW) | Frequency (GHz) |
|---:|---:|---:|
| 178 | 0.0 | — |
| 184 | 7.8 | 9.129 |
| 190 | 13.4 (Half Power) | 9.144 |
| 194 | 21.2 | 9.157 |
| 198 | 26.8 (Peak) | 9.168 |
| 203 | 21.0 | 9.183 |
| 208 | 13.4 (Half Power) | 9.206 |
| 214 | 6.2 | 9.219 |
| 219 | 0.0 | — |

#### Mode 2 (N = 2¾)

- Peak Repeller Voltage: -140 V
- Peak Output Power: 19.8 mW

| Repeller Voltage (V) | Output Power (mW) | Frequency (GHz) |
|---:|---:|---:|
| 118 | 0.0 | — |
| 124 | 5.8 | 9.126 |
| 130 | 9.9 (Half Power) | 9.141 |
| 135 | 15.9 | 9.158 |
| 140 | 19.8 (Peak) | 9.173 |
| 144 | 15.4 | 9.189 |
| 148 | 9.9 (Half Power) | 9.211 |
| 153 | 4.5 | 9.225 |
| 158 | 0.0 | — |

#### Mode 3 (N = 3¾)

- Peak Repeller Voltage: -92 V
- Peak Output Power: 11.8 mW

| Repeller Voltage (V) | Output Power (mW) | Frequency (GHz) |
|---:|---:|---:|
| 73 | 0.0 | — |
| 79 | 3.2 | 9.121 |
| 84 | 5.9 (Half Power) | 9.137 |
| 88 | 9.5 | 9.155 |
| 92 | 11.8 (Peak) | 9.176 |
| 95 | 9.4 | 9.193 |
| 98 | 5.9 (Half Power) | 9.216 |
| 103 | 2.5 | 9.231 |
| 108 | 0.0 | — |

---

### Formulae

**1. Electronic Tuning Range (ETR)**

\[
ETR = (f_2-f_1)\times 1000
\]

**2. Electronic Tuning Sensitivity (ETS)**

\[
ETS = \frac{ETR}{\Delta V}
\]

**3. Transit Time**

\[
T_0 = \frac{N}{f_0}
\]

where \(N=n+\frac{3}{4}\).

---

### Inferences from Observations

- **Mode Number:** As the magnitude of repeller voltage decreases, the mode number increases.
- **Power Variation:** The first mode produces higher output power compared to the higher-order modes.
- **Electronic Tuning Range:** The tuning range increases slightly with higher-order modes.
- **Tuning Sensitivity:** Higher-order modes show greater frequency variation for a given change in repeller voltage.
- **Transit Time:** Transit time increases with the mode number.

## Graph

Plot the following graphs using the observed readings:

1. Repeller voltage versus output power.
2. Repeller voltage versus frequency.

<img width="696" height="423" alt="Mode Characteristics Graph" src="https://github.com/user-attachments/assets/1f01c9ca-3b97-443d-b579-f073c98cbd41" />

---

## Precautions

1. Check all connections before switching on the equipment.
2. Keep all knobs at their initial positions before switching on the power supply.
3. Ensure that HT is OFF before switching on the mains supply.
4. Keep the beam voltage knob fully anti-clockwise initially.
5. Do not allow the beam current to exceed 30 mA.
6. Allow sufficient warm-up time before taking readings.
7. Make all connections properly.
8. Do not look directly into the waveguide.
9. Handle the frequency meter carefully and rotate it slowly.
10. After the experiment, switch off the mains and return all knobs to their initial positions.
11. Follow the voltage limits specified by the laboratory equipment manual.

## Conclusion

Thus, the mode characteristics of the reflex klystron were studied, and the mode number, transit time, electronic tuning range (ETR) and electronic tuning sensitivity (ETS) were determined.
