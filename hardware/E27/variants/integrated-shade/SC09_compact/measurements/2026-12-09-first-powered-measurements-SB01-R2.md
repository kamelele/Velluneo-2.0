# SC09-SB01-R2 — first powered bench measurements (record 01)

**Record date:** 2026-12-09 (conversation/report date; source image capture timestamps not independently checked)  
**Circuit:** Velluneo E27, non-isolated LED driver SC09-SB01-R2 / LYT1603D  
**Reference PCB revision:** `f52c440eeec655a3e7bda829f08033818973f28b` (before this record)  
**Repository branch:** `concept/integrated-shade-nonisolated-buck`  
**Status:** Owner-supplied preliminary measured evidence; **not** an independent laboratory verification, test authorization or product-release approval.

## 1. Purpose and evidence

Record the **first actual output-voltage observations** of an assembled SC09-SB01-R2 prototype under three nominal resistive loads and with the external load disconnected. The project owner supplied photographs of the bench setup, UNI-T UT81B instrument display and a short no-load video in the project conversation.

These photographs/video **are not committed with this text report**. Values below were transcribed from the submitted instrument display and previously reviewed video frames, not from exported instrument data. Treat configuration attribution and numerical precision accordingly.

The photographed bench uses the SC09 prototype PCB, screw terminals and resistive test loads. The output voltage was observed at externally wired output terminals corresponding to the J2 output interface. Exact resistor values, connections and the actual line supply voltage were not independently checked or recorded with a calibrated test instrument.

**Instrument:** UNI-T UT81B, DC voltage / oscilloscope display. For loaded captures, the display shows 20 V/div and 20 ms/div. No-load footage was described with a coarser 50 V/div setting; no calibrated waveform export was supplied.

## 2. Load configurations and observed results

Design reference: approximately **133.4 mA external LED current at 60 V**, estimated in [NORMAL_REVIEW.SB01-R2.md](../NORMAL_REVIEW.SB01-R2.md). The loads below are reported nominal resistor configurations; their actual assembled equivalent resistances have not been independently measured.

| Test | External load (nominal) | Nominal R_eq | Observed UT81B DC output | Design-predicted U at 133.4 mA | Estimated external I=U/R_eq | Estimated load P=U²/R_eq |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **A** | 470 Ω / 20 W in parallel with 4.7 kΩ / 5 W | 427.27 Ω | **56.6 V** | 57.00 V | **132.47 mA** | **7.50 W** |
| **B** | 470 Ω / 20 W in parallel with 10 kΩ / 3 W | 448.90 Ω | **59.0 V** | 59.88 V | **131.43 mA** | **7.75 W** |
| **C** | 470 Ω / 20 W only | 470.00 Ω | **61.5 V** | 62.70 V | **130.85 mA** | **8.05 W** |
| **D** | External circuit open / no external resistor load | — | **Variable: 66.1–75.2 V in sampled frames** | Not applicable | Not calculated | Not calculated |

*Loaded results use one representative displayed DC voltage per configuration. An earlier separate image for A showed 56.7 V; the final A capture showed 56.6 V and is used in the table. The D range is only the minimum and maximum of the **observed sampled readings**, not verified waveform extrema or a continuous min/max capture.*

### No-load observations (test D)

Selected no-load video frames showed values including **66.1 V, 68.8 V, 69.8 V, 70.6 V, 70.8 V, 74.3 V and 75.2 V**. The output display changed substantially over the recording. The external load was removed; internal output bleeder paths may still draw current.

This indicates **nonconstant displayed output voltage with no external load**. It does **not** establish the transient peak, the actual OVP trip threshold, restart/hiccup events, cycle period or protection effectiveness. An appropriate time-resolved capture and a defined procedure would be required to determine the mechanism.

## 3. Calculation basis

For the three nominal resistive loads:

- `R_A = (470 × 4700)/(470 + 4700) = 427.2727 Ω`
- `R_B = (470 × 10000)/(470 + 10000) = 448.9016 Ω`
- `R_C = 470 Ω`
- `I_load,est = U_display,DC / R_nom`
- `P_load,est = U_display,DC² / R_nom`

The estimates assume actual resistor values close to their nominal ratings and a sufficiently small AC ripple contribution. They are **calculated estimates**, **not direct ammeter measurements**. If the ripple is appreciable, mean resistor power must be computed using the full voltage RMS, not only the displayed DC level.

The calculated nominal-load currents span **130.85–132.47 mA**, a spread of about **1.62 mA (~1.2% of their midpoint)**. This is a useful first indication of approximate constant-current behavior over the three nominal load cases, **not** verification of specified regulation across supply voltage, ambient temperature, true LED forward-voltage characteristics or resistor tolerance.

The loaded measured voltages are below the simple 133.4 mA design predictions by approximately **0.40 V (A)**, **0.88 V (B)** and **1.20 V (C)**. No pass/fail criterion is assigned without an agreed tolerance and measurement uncertainty.

## 4. Oscilloscope evidence and limits

The 2026-12-09 UT81B loaded traces appear approximately horizontal **at the photographed 20 V/div scale**. At that setting they cannot resolve output ripple, 100 Hz modulation, switching ripple or brief disturbances. **A follow-up DSO2C10 measurement on 2026-12-14 resolves ~100 Hz output ripple for load A; see Section 8.** Load B/C ripple, start-up waveform, load-step capture, and triggered no-load transients remain unrecorded.

The UT81B was used as the available oscilloscope/DMM. The actual probe topology, attenuation, instrument specification applicability and calibration status were not recorded. No electrical-safety or galvanic-isolation assessment of the bench is implied by these observations.

## 5. Missing measurements / next documented tests

1. Measure **actual isolated load-network DC resistance** for A, B and C, and record resistor tolerances and the wiring configuration, with supply disconnected and discharge verified.
2. Complete matched input **U_AC, I_AC RMS, real input P, apparent power and power factor** measurements with a suitable instrument for each *identified load*, including the actual line voltage used in these trials. A preliminary **8.6 W then 8.5 W** input-power observation (2026-12-14) is now attributed to **load A by the operator's follow-up confirmation**; timing and synchronized output reading remain unconfirmed; see Section 9.
3. Repeat loaded output voltage ripple **Vpp / frequency** for **B and C** using a suitable differential or genuinely isolated measurement path; load **A** was measured on 2026-12-14 (Section 8). Capture a start-up waveform and check any long-period oscillation.
4. Measure temperature rise of **U1, T1, legacy L1 (100 Ω damper), RF1, C6**, and the external 470 Ω load after a defined warm-up time.
5. Under a separately reviewed procedure, characterize open-load voltage/time behavior, OVP and automatic restart if present. No destructive fault injection is part of this first measurement record.
6. Repeat at relevant input and thermal corners if required for a later acceptance packet; do not infer 207–253 VAC qualification from these observations.

**Unrecorded conditions:** independently measured input voltage, ambient temperature, calibrated current, input power, ripple Vpp for B/C, high-speed transients, exact resistance, source video completeness and repeatable thermal steady state. No EMI, surge, short-circuit, output safety or optical measurements were performed as part of this report. For the 2026-12-14 A follow-up, one-off captures were provided but a controlled elapsed warm-up time was not independently verified.

## 6. Evidence provenance

Source files supplied in the conversation, **not uploaded to GitHub**:

| Evidence | Conversation attachment filename | Recorded observation |
| --- | --- | --- |
| Test A bench and display | `6465.jpg`, `6466.jpg` | 56.6 V DC, scope overview |
| Test B bench and display | `6468.jpg`, `6467.jpg` | 59.0 V DC, scope overview |
| Test C bench and display | `6470.jpg`, `6471.jpg` | 61.5 V DC, scope overview |
| No external load bench and video | `6475.jpg`, `6473.mp4` | Changing DC readings, sampled 66.1–75.2 V |
| Follow-up A, AC-coupled oscilloscope | `6742.jpg`, `6743.jpg` | 99.44 / 99.84 Hz; 3.06 / 3.08 Vpp |
| Follow-up A, DC-coupled oscilloscope | `6744.jpg` | Avg 56.3 V, RMS 56.31 V, min 54.8 V, max 58.4 V, 3.6 Vpp |

These filenames identify conversation evidence only; they are not links to repository artifacts. Original media must be retained separately if the report is later used as formal traceable test evidence.

## 7. Engineering status and change scope

- **New evidence:** preliminary owner-supplied output-voltage observations for four load cases, plus explicitly labeled estimates derived from them.
- **No new design qualification:** this record does not convert the earlier desk review into a measured release approval and does not establish safety, EMC, LED efficacy or OVP compliance.
- **Electrical context:** SC09-SB01-R2 is **non-isolated**, and its output is mains-referenced; instrument setup and powered-test conditions require their own documented review.
- **Changed design artifacts:** none; this addition is a Markdown measurement report only.
- **CAD/kit checks:** not run (no CAD, rule, PCB, BOM or manufacturing source changes).
- **Independent review:** not performed as part of recording the user-provided observations. No stage approval is claimed.

See [README.SB01-R2.md](../README.SB01-R2.md), [NORMAL_REVIEW.SB01-R2.md](../NORMAL_REVIEW.SB01-R2.md), [prototype-gates.SB01.json](../prototype-gates.SB01.json) and [BRINGUP_UNPOWERED.md](../release-refinement-R2/BRINGUP_UNPOWERED.md) for design basis, outstanding gates and the prior pre-power verification scope.

## 8. Supplementary oscilloscope measurements — load A (2026-12-14)

**Status:** Follow-up to record 01; owner-supplied photographs of actual oscilloscope screens, not independently calibrated laboratory measurements. This is a separate measurement session from the 2026-12-09 UT81B readings. No new CAD/PCB/BOM changes.

**Equipment and configuration observed/reported:** Hantek DSO2C10 digital oscilloscope, Hantek HT8050 high-voltage differential probe set physically to **1/50**, and the DSO2C10 CH1 **Probe = 50X** (as confirmed by the operator in conversation). Data are reported in **output-side volts** with these matching probe settings; **do not multiply by another factor of 50**. CH1 bandwidth limit enabled (BW). External nominal load **A = 470 Ω in parallel with 4.7 kΩ = 427.2727 Ω**. Exact resistor values and line voltage were not independently measured.

### 8.1 AC-coupled ripple captures (photos `6742.jpg`, `6743.jpg`)

| Measure | Capture 1 | Capture 2 |
| --- | ---: | ---: |
| CH1 coupling | AC | AC |
| Vertical scale shown | 500 mV/div | 500 mV/div |
| Horizontal scale | 2 ms/div | 2 ms/div |
| Output voltage ripple, Pk-Pk | **3.06 V** | **3.08 V** |
| Dominant displayed frequency | **99.44 Hz** | **99.84 Hz** |
| Scope state | STOP / held acquisition | STOP / held acquisition |

The ripple is near **100 Hz**, as expected for a 50 Hz full-wave mains-related component. The two peak-to-peak readings differ by **0.02 V (~0.65%)**. These two selected acquisitions show similar amplitudes, **not** a long-term stability or noise qualification. A 20 MHz bandwidth limit was shown enabled on the channel; the 100 Hz measurement does not characterize wide-band switching spikes or LED optical flicker.

### 8.2 DC-coupled waveform and amplitude summary (photo `6744.jpg`)

| Displayed item | Recorded value |
| --- | ---: |
| CH1 coupling | DC |
| Horizontal scale | 5 ms/div |
| Vertical scale | 10 V/div |
| Voltage mean (Avg) | **56.3 V** |
| Total waveform RMS | **56.31 V** |
| Minimum (Vmin) | **54.8 V** |
| Maximum (Vmax) | **58.4 V** |
| Peak-to-peak (Pk-Pk) | **3.6 V** |

The earlier UT81B result for load A was **56.6 V**; this Hantek follow-up gave **56.3 V**, a difference of **0.3 V (~0.53%)**. These readings were not simultaneous, so the difference cannot be assigned solely to meter uncertainty or supply drift.

For nominal **R = 427.2727 Ω**, the calculated mean load current from Hantek Avg is **131.77 mA** (not a direct current measurement), and the calculated load power using the displayed **total RMS voltage** is **7.42 W**. At a representative AC-coupled ripple of **3.07 Vpp**, estimated current ripple for a *pure resistive* load is **7.19 mApp**; this is **not** the measured ripple of an actual LED panel.

The DC-coupled Pk-Pk (**3.6 V**) and the AC-coupled values (**3.06–3.08 V**) come from separate acquisitions, different coupling settings and display scales. They should **not** be silently merged into a single exact number or interpreted as proof of intermittent fault behavior. Short peaks, trigger phase, waveform duration, drift and instrument limitations can influence the displayed extrema. Automated measurements displaying `*****` or `Overshoot = 200%` on the DC screen are **not** treated as meaningful here.

### 8.3 Interpretation and open verification

- The prototype produced approximately **56.3 V average** under nominal load A during this follow-up.
- The observed ripple component is **approximately 3.1 Vpp at approximately 100 Hz** in the AC-coupled captures; corresponding full DC waveform extrema were **54.8–58.4 V** in the separate capture.
- The output has a non-negligible mains-related ripple. This does **not** demonstrate optical flicker compliance or performance with a real LED string.
- Exact probe calibration/accuracy, AC coupling transfer characteristics, thermal steady state, input voltage, and actual load resistance were not independently established.
- Next: collect equivalent **DC Avg/RMS/min/max and AC Pk-Pk/frequency** sets for load **B**, then **C**; separately measure input real power/PF, start-up behavior and temperature. Keep the existing SC09 mains-referenced output measurement precautions.

**Source photographs:** `6742.jpg`, `6743.jpg`, `6744.jpg` were posted in the project conversation; binary images are **not** committed to this repository. Preserve originals for later formal test traceability.

## 9. Supplementary input real-power observation (2026-12-14)

**Instrument:** UNI-T **UT230B-EU** plug-in power meter (manufacturer product specifications: https://meters.uni-trend.com/product/ut230b-eu/). **Evidence:** user-supplied photograph `6746.jpg` shows the upper display labeled `Power` with **8.6 W** (and energy `0.000 kWh`, a short-record / display-resolution reading, not an efficiency measurement).

The operator additionally reported that the wattmeter **later displayed 8.5 W** while the circuit remained running. The elapsed time, simultaneous oscilloscope or DMM reading, ambient temperature and AC line voltage were **not supplied** in that message. The operator **subsequently confirmed that the wattmeter readings were taken with load A** (470 Ω in parallel with 4.7 kΩ); this clarification is operator testimony, not separately visible in the original wattmeter photograph. The 8.5 W follow-up is **verbal operator evidence**, not visible in photo `6746.jpg`. Record this as **input active-power observation only**, not a certified efficiency result.

| Observation | Value | Evidence |
| --- | ---: | --- |
| Displayed input active power, photo | **8.6 W** | UT230B-EU photo `6746.jpg` |
| Later input active-power reading | **8.5 W** | Operator statement in conversation |
| Difference | **-0.1 W (~-1.16% of 8.6 W)** | Arithmetic only |
| Test load | **A: 470 Ω || 4.7 kΩ, nominal 427.2727 Ω** | Operator follow-up confirmation |
| Time elapsed / line voltage / PF | **Not confirmed** | Further log required |

The product sheet states a nominal **1–3680 W power range and ±1% power accuracy** for the UT230B-EU; this headline specification does not eliminate display rounding, waveform and setup uncertainty. A one-digit change at the **0.1 W display resolution** should not be attributed conclusively to heating. The apparent decline could also involve line variation, displayed rounding or normal instrument variation.

**Conditional efficiency estimates for CONFIRMED LOAD A (NOT measured synchronized efficiency):**

- **Confirmed load A:** use the separate 2026-12-14 DSO2C10 **56.31 V full RMS** and nominal **427.2727 Ω** to estimate **7.421 W** load output, yielding **86.3% at 8.6 W** or **87.3% at 8.5 W** as non-simultaneous illustrative ratios. The input and output readings were not verified simultaneous. 
- No efficiency claim is made for **load B or C** from this wattmeter photograph.
- **Do not adopt either efficiency as a tested result** without identifying the load and measuring accurate input real power and output RMS voltage during the same stable operating condition.

**Next evidence needed:** record input AC voltage, current RMS, power factor and real power using the meter's `MODEL` key, together with a **simultaneous** output reading for confirmed load A; then repeat for B and C as appropriate. All input wiring and the non-isolated output remain under the already documented laboratory test setup restrictions.

**Media provenance:** `6746.jpg` is a conversation attachment, **not committed to GitHub**.

## 10. Input readings immediately after switch-on, cold load A (2026-12-14)

**Operator's test condition:** load **A** (470 Ω in parallel with 4.7 kΩ, nominal 427.2727 Ω), readings collected **immediately after energizing while the resistor load was still cold**. These are sequential screen photographs from a **UNI-T UT230B-EU**, not time-synchronized instrument exports and **not** an inrush-current capture. Ambient, exact elapsed time and simultaneous output voltage are unrecorded.

| Parameter | Screen value | Evidence |
| --- | ---: | --- |
| Input real power P | **8.8 W** | `6750.jpg` |
| Input power factor PF | **0.89** | `6749.jpg` |
| Input RMS voltage U | **239.0 V AC** | `6748.jpg` |
| Input RMS current I | **0.041 A** (41 mA) | `6747.jpg` |
| Apparent power S = U × I | **9.799 VA** | Calculated from displayed U and I |
| Cross-check real power = U × I × PF | **8.721 W** | Calculated from displayed U, I and PF |

The independently displayed active-power reading (**8.8 W**) and the rounded product (**8.72 W**) differ by about **0.08 W (~0.9%)**, consistent with screen rounding and/or sequential measurement variation. No claim is made about formally verified wattmeter precision. Input voltage **239.0 V AC** falls inside the project's nominal 207–253 V AC design analysis window, but this single observation does not qualify the entire range.

A previous warm-up observation for the **same load A** was **8.6 W**, later **8.5 W**, reported by the operator and separately logged in Section 9. These are **different time-condition observations**, not synchronous data. Difference from immediate 8.8 W to later 8.5 W is **0.3 W (~3.4%)**. Heating, line changes, wattmeter display rounding and measurement conditions are unresolved possible contributors; do not identify a proven causal mechanism.

**Illustrative only:** previous output A measurement showed **56.31 V total RMS**, implying **7.421 W** at *nominal* 427.2727 Ω, so an unmatched output/input ratio at 8.8 W would be **84.3%**. This is **not a measured cold-start or steady-state efficiency**, because output voltage was not measured concurrently with the cold input values. Follow up with near-simultaneous measurements after defined stabilization, and separately record resistor and board temperatures if a thermal run is conducted.

**Media provenance:** `6750.jpg`, `6749.jpg`, `6748.jpg`, `6747.jpg` were provided in this project conversation; image files are **not committed to GitHub**.

## 11. Five-minute warm-up input power readings — load A (2026-12-14)

**Operator-reported timing:** approximately **5 minutes after energizing** the SC09-SB01-R2 with **load A = 470 Ω in parallel with 4.7 kΩ**. These are sequential photographs of the **UNI-T UT230B-EU**, not synchronized or calibrated multichannel data. The thermal state of the PCB and the load was not directly measured.

| Parameter | Cold / immediately after switch-on | At approximately 5 min | 5-min evidence |
| --- | ---: | ---: | --- |
| Input RMS voltage | 239.0 V AC | **238.5 V AC** | `6752.jpg` |
| Input RMS current | 0.041 A | **0.040 A** | `6751.jpg` |
| Input real power | 8.8 W | **8.5 W** | `6754.jpg` |
| Power factor PF | 0.89 | **0.89** | `6753.jpg` |
| Apparent power (calculated U×I) | 9.799 VA | **9.540 VA** | derived |
| P cross-check (U×I×PF) | 8.721 W | **8.491 W** | derived |

From the displayed values, input real power declined **0.3 W, approximately 3.4%** over the observation interval. Input voltage also changed by **-0.5 V**, and the displayed input current rounded from 41 mA to 40 mA; PF stayed at displayed 0.89. The 5-minute algebraic power cross-check **238.5 × 0.040 × 0.89 = 8.4906 W** agrees closely with the 8.5 W display, allowing for rounding.

**Interpretation limit:** these readings establish the meter's displayed input properties at the two times only. They do **not** show whether the load/PCB reached thermal steady state, isolate temperature as the cause of the 0.3 W change, measure inrush, or produce a synchronized efficiency figure. Output voltage and load temperature at the five-minute point remain unavailable. A corresponding **10-minute** set is pending (the operator indicated it would be collected), not assumed.

**Media provenance:** `6751.jpg`, `6752.jpg`, `6753.jpg`, `6754.jpg` were posted in the project conversation; image files are **not committed to GitHub**.

## 12. Ten-minute warm-up input and output readings — load A (2026-12-14)

**Operator-reported timing:** approximately **10 minutes after energizing** SC09-SB01-R2 under confirmed **load A = 470 Ω in parallel with 4.7 kΩ** (nominal **427.2727 Ω**). The UNI-T UT230B-EU input-meter readings and a Hantek DSO2C10 / HT8050 differential output capture were photographed sequentially, not logged as synchronous time-stamped multichannel data. The temperatures of the load and PCB were not independently measured.

| Parameter | Cold / shortly after start | 5 minutes | ~10 minutes | 10-min evidence |
| --- | ---: | ---: | ---: | --- |
| Input AC voltage RMS | 239.0 V | 238.5 V | **239.0 V** | `6759.jpg` |
| Input AC current RMS | 0.041 A | 0.040 A | **0.040 A** | `6760.jpg` |
| Input active power | 8.8 W | 8.5 W | **8.5 W** | `6757.jpg` |
| Input power factor | 0.89 | 0.89 | **0.88** | `6758.jpg` |
| Output voltage Avg (DSO) | — | — | **56.12 V** | `6756.jpg` |
| Output voltage total RMS (DSO) | — | — | **56.13 V** | `6756.jpg` |
| Output voltage min / max (DSO) | — | — | **54.4 V / 58.0 V** | `6756.jpg` |
| Output voltage Pk-Pk (DC-coupled DSO) | — | — | **3.6 V** | `6756.jpg` |

The DSO capture shows CH1 DC coupling, **5 ms/div**, **10 V/div**, and enabled channel bandwidth limit (BW status in earlier capture). This peak-to-peak figure from DC coupling is a separate acquisition from the **3.06–3.08 Vpp / ~100 Hz** AC-coupled captures in Section 8. Frequency is blank (unavailable) in the ten-minute DC screen and is **not** recorded as a ten-minute measurement.

### Derived, not direct measurements

- Five-minute and ten-minute power consumption were both displayed as **8.5 W**; this demonstrates agreement at the **0.1 W display resolution** for the operator's reported elapsed times, not proof of thermal equilibrium.
- At 10 min: **S = 239.0 V × 0.040 A = 9.56 VA**; **P reconstructed from rounded values = 239.0 × 0.040 × 0.88 = 8.41 W**, versus displayed **8.5 W**. The ~0.09 W difference is plausibly associated with separate screen samples, rounding and meter accuracy.
- Calculated nominal mean output current: **131.34 mA** using 56.12 V / 427.2727 Ω.
- Calculated nominal resistor output power: **7.374 W** using the displayed **total** output voltage RMS of 56.13 V.
- **Indicative** input/output power ratio: **86.7%**, using separately photographed readings of 8.5 W (input) and 7.374 W (nominal load output). This is **not** an uncertainty-qualified or strictly simultaneous measurement of conversion efficiency.
- Compared with the earlier A DC screenshot mean **56.3 V**, mean output voltage is lower by **0.18 V (~0.32%)**; the timing of the earlier acquisition relative to cold start was not independently verified. These short observations indicate approximate electrical stability but do not establish temperature or long-term stability.
- Over the cold-to-10-min observation period, displayed input active power changed from **8.8 W to 8.5 W**; avoid assigning a unique thermal cause without temperature and line-controlled data.

**Next work:** preserve data and move to equivalent DC / AC ripple and input measurements for load B and subsequently C, with all load reconfiguration performed after disconnecting and checking output capacitor discharge. A prolonged thermal qualification requires a temperature measurement method and heat-safe resistor mounting.

**Media provenance:** original uploaded `6756.jpg`, `6757.jpg`, `6758.jpg`, `6759.jpg`, `6760.jpg` remain conversation evidence; photo files are **not committed to GitHub**.

## 13. Load B — one-minute DC oscilloscope observation (2026-12-14)

**Operator-reported timing:** approximately **1 minute** after switch-on with **load B = 470 Ω in parallel with 10 kΩ** (nominal **448.90162 Ω**). The photo `6761.jpg` shows the Hantek DSO2C10 screen with CH1 DC coupling, **5 ms/div** and **10 V/div**. The previously confirmed HT8050 differential probe physical 1/50 and CH1 50X attenuation settings were presumed unchanged, but not separately reverified from this screenshot.

| Displayed / calculated parameter | Result | Basis |
| --- | ---: | --- |
| Output voltage Avg | **59.25 V** | DSO display `6761.jpg` |
| Output voltage total RMS | **59.25 V** | DSO display |
| Output voltage Vmin | **57.6 V** | DSO display |
| Output voltage Vmax | **61.2 V** | DSO display |
| Output Pk-Pk, DC coupled | **3.6 V** | DSO display |
| Output mean current estimate | **131.99 mA** | 59.25 V / nominal load resistance |
| Output real power estimate | **7.820 W** | (59.25 V RMS)^2 / nominal load resistance |

**Comparison:** an earlier 2026-12-09 UT81B reading for load B was **59.0 V DC**. The 2026-12-14 DSO mean was **0.25 V (~0.42%)** higher; tests were not synchronized or at controlled equal temperatures or input voltage, so the difference is descriptive, not a drift specification.

The displayed DC-coupled Pk-Pk (**3.6 V**) happens to equal the **A** ten-minute DC-coupled Pk-Pk result, but **a separate AC-coupled capture of load B**, including frequency and ripple Pk-Pk, remains pending. Automated `Freq = *****` on the largely DC waveform is not treated as a measured frequency. **Input power, PF, actual loaded resistance, and thermal condition were not provided for this load B screenshot.** No tested efficiency is calculated.

**Media provenance:** `6761.jpg` is a photograph uploaded in this project conversation; binary photo not committed to GitHub.

## 14. Load B — AC-coupled ripple capture (2026-12-14)

**Source:** Hantek DSO2C10 photograph `6763.jpg`, owner-supplied. **Load:** B = 470 Ω in parallel with 10 kΩ, nominal **448.9016 Ω**. The previously reported Hantek HT8050 physical 1/50 attenuation and DSO channel 50X probe setting are assumed maintained; their simultaneous state is not independently visible in this screen capture.

| Displayed item | Recorded value |
| --- | ---: |
| CH1 coupling | **AC** |
| CH1 vertical scale shown | **500 mV/div** |
| Horizontal scale | **2 ms/div** |
| AC-coupled peak-to-peak ripple | **3.14 Vpp** |
| Automatic frequency display (photo reading) | **approximately 109.65 Hz** |
| Trigger status | **TD** (triggered) |
| Sample rate / depth | **125.00 kSa/s**, **4 kpt** |

**Comparison:** load A AC ripple captures were **3.06 Vpp** and **3.08 Vpp**, approximately **99.44 Hz** and **99.84 Hz** (Section 8). Load B ripple amplitude **3.14 Vpp** is approximately **0.07 Vpp** above their mean (~3.07 Vpp). At **448.9016 Ω nominal**, this corresponds to approximately **7.00 mApp** resistive-load ripple, estimated by U/R, not directly measured LED current ripple.

**Frequency limitation:** the automatically displayed frequency value in `6763.jpg` appears to read **approximately 109.65 Hz**, above the expected **100 Hz** mains-double-frequency modulation. The wave shape has switching/noise spikes and the automatic frequency algorithm may be perturbed; **repeat the frequency measurement**, preferably with waveform cursors or a saved acquisition, before concluding the fundamental ripple frequency differs from 100 Hz. The trace visually spans roughly 10 ms cycles. Do not silently substitute 100 Hz for the displayed number.

**Not yet logged:** load B input power, PF, long-term temperature stabilization, a repeated AC ripple capture, and the same Hantek dataset for load C.

**Media provenance:** `6763.jpg` is part of the chat measurement evidence; the binary photo is **not committed to GitHub**.

## 15. Load B — one-minute input power-meter readings (2026-12-14)

**Operator-reported timing:** approximately **1 minute** after energizing the SC09-SB01-R2 with **load B = 470 Ω in parallel with 10 kΩ**, nominal **448.9016 Ω**. Four photographs of **UNI-T UT230B-EU** power meter readings were supplied in the conversation. These photographs are sequential screen observations rather than a synchronized multi-instrument recording.

| Parameter | Input meter reading | Evidence |
| --- | ---: | --- |
| Input active power | **8.9 W** | `6764.jpg` |
| Input power factor | **0.89** | `6765.jpg` |
| Input RMS voltage | **239.2 V AC** | `6766.jpg` |
| Input RMS current | **0.042 A** (42 mA) | `6767.jpg` |
| Apparent power (calculated U×I) | **10.0464 VA** | Derived from rounded readings |
| Input active power cross-check (U×I×PF) | **8.9413 W** | Derived from rounded readings |

The product of rounded U, I and PF agrees with the separate real-power reading **8.9 W** to within approximately **0.04 W**. This checks internal plausibility but not independent calibration, input waveform quality or true timing simultaneity.

### Conditional input/output ratio for load B

The separate DSO2C10 reading from approximately one minute after switch-on for B (Section 13) was **59.25 V total RMS**. At the nominal equivalent resistance **448.9016 Ω**, inferred load power was **7.820 W**. Combining it with the photographed input power of **8.9 W** gives an **indicative efficiency ratio of approximately 87.9%** (7.820/8.9). **It is not a traceable simultaneous efficiency measurement**: meter screens were photographed separately, the exact resistor values are not measured, and instrument uncertainty has not been propagated.

The B ripple capture (Section 14) showed **3.14 Vpp AC-coupled**; this should not be confused with the output DC mean or RMS used to calculate power.

**Still open for B:** repeat measurements after warm-up if required, precise frequency assessment of the ripple, calibrated or near-synchronous power measurements, actual load resistance, ambient and component temperatures. Then collect C data with the same format.

**Media provenance:** `6764.jpg`, `6765.jpg`, `6766.jpg`, `6767.jpg` are owner-supplied conversation photos and are **not committed to GitHub**.

## 16. Load C — first DC-coupled oscilloscope capture (2026-12-14)

**Source:** Hantek DSO2C10 screen photograph `6768.jpg`, supplied by the operator. **Load C:** **470 Ω / 20 W** alone, nominal resistance 470 Ω. The HT8050 differential probe physical 1/50 attenuation and DSO2C10 CH1 Probe 50X settings were used for the preceding tests and are assumed unchanged here; this is **not independently reconfirmed** in `6768.jpg`.

| Observed setting or measurement | Value |
| --- | ---: |
| CH1 coupling | **DC** |
| Horizontal time base | **5 ms/div** |
| CH1 vertical scale | **10 V/div** |
| Output voltage Avg | **61.89 V** |
| Output voltage RMS | **61.89 V** |
| Output voltage Vmin | **60.4 V** |
| Output voltage Vmax | **63.6 V** |
| Output DC-coupled peak-to-peak voltage | **3.2 Vpp** |
| Output mean current estimate, nominal 470 Ω | **131.68 mA** (derived, not directly measured) |
| Output resistor power estimate, nominal 470 Ω | **8.150 W** (derived using displayed RMS voltage) |

The preceding 2026-12-09 handheld instrument result for load C was **61.5 V DC**. The DSO mean here is **0.39 V (~0.63%) higher**; the readings were obtained in different sessions with uncontrolled input voltage and thermal state, so this is not a quantified drift.

For comparison only, earlier 2026-12-14 DC-coupled screen measurements for loads A and B displayed **3.6 Vpp** each; C displays **3.2 Vpp** in this acquisition. Do **not** infer a definitive regulation trend solely from separate peak measurements. The DC screen shows no meaningful `Freq` value (`*****`); this is not a frequency result.

**Next evidence required:** collect **AC-coupled ripple Pk-Pk and frequency** for C (same HT8050 settings, channel AC coupling, about 500 mV/div and 2 ms/div used for A/B); then input active power, AC voltage, RMS current and PF from the UNI-T UT230B-EU. The displayed value **61.89 V** alone does not establish synchronized conversion efficiency.

**Provenance:** conversation image `6768.jpg`; binary photo not uploaded to the GitHub repository.

## 17. Load C — input power and AC-coupled ripple, approximately 1 min (2026-12-14)

**Test case:** C, external load **470 Ω / 20 W** alone. Operator indicated the captured observations were taken at approximately **one minute**. The previously used Hantek HT8050 differential probe physical 1/50 attenuation and DSO2C10 CH1 50X setting are presumed unchanged (not visible together in the screenshots). Screen photos are not calibration certificates or synchronized multimeter/scope records.

### 17.1 Input-power meter readings (UNI-T UT230B-EU)

| Displayed parameter | Value | Evidence |
| --- | ---: | --- |
| Real input power | **9.3 W** | `6770.jpg` |
| Power factor PF | **0.89** | `6771.jpg` |
| AC input voltage RMS | **239.3 V** | `6772.jpg` |
| AC input current RMS | **0.043 A (43 mA)** | `6773.jpg` |
| Apparent power S (U × I) | **10.29 VA** | Calculated from rounded displays |
| Arithmetic check P = U × I × PF | **9.16 W** | Calculated from rounded displays |

The 9.16 W cross-check and photographed 9.3 W differ by about 0.14 W (~1.5%), not necessarily evidence of a fault; these are individually rounded sequential displays, and measurement precision has not been established at this operating point.

The separate load C **DC-coupled** capture `6768.jpg` (Section 16) displayed output RMS **61.89 V**, giving **8.150 W** at *nominal* load resistance 470 Ω. The ratio to **9.3 W** input is **87.6% indicative efficiency**. This **is not a simultaneous calibrated efficiency measurement**, since the timing is only approximate and nominal resistance was assumed.

### 17.2 First AC-coupled attempt: coarse scale (`6769.jpg`)

- CH1 AC coupling, **5 ms/div**, **10 V/div**.
- Displayed **Pk-Pk = 4.0 V**, `Freq = 25.28 Hz` and `Period = 39.56 ms`.
- At 10 V/div the ripple is a very small screen deflection; automatic period/frequency estimates are not reliable. **Do not treat 25.28 Hz as an established ripple fundamental.** This acquisition is preserved as a superseded, preliminary attempt.

### 17.3 Corrected AC-coupled acquisition (`6774.jpg`)

| Setting/reading | Captured value |
| --- | ---: |
| CH1 coupling | **AC** |
| Horizontal scale | **2 ms/div** |
| Vertical scale | **500 mV/div** |
| Acquisition | **125.00 kSa/s**, 4 kpt, trigger status **TD** |
| Ripple voltage Pk-Pk | **3.5 Vpp** |
| Automatic frequency | **110.33 Hz** |
| Automatic period | **9.06 ms** |
| AC-coupled RMS | **934.59 mV** |
| AC-coupled Vmin / Vmax | **-1.74 V / +1.76 V** |

This corrected capture **supersedes** the coarse-scale 4.0 Vpp/25.28 Hz observation for working comparison. Compared with A's 3.06–3.08 Vpp and B's 3.14 Vpp AC-coupled readings, C's **3.5 Vpp** is somewhat higher in this sample. For an ideal **470 Ω** resistor, this corresponds to approximately **7.45 mApp** peak-to-peak load-current ripple. It is not a measurement of current modulation in an LED panel.

**Limitations:** the center ripple peak touches or extends beyond the **top edge of the visible graticule**, so the displayed wave may be partially off-screen; a repeated capture with the waveform centered or a temporarily coarser scale is advisable to verify peak-to-peak. The automatic frequency reading **110.33 Hz** is above the nominal **100 Hz** mains-double-frequency expectation, and the trace contains short switching spikes. Verify the period with scope time cursors over several full cycles before claiming a frequency change; do not silently replace the displayed value with 100 Hz.

**Working status:** basic load A/B/C DC output, input power and AC ripple measurements have been obtained, but more accurate ripple verification and startup/thermal tests remain open. No temperature, actual resistance, optical flicker, galvanic isolation or mains safety compliance has been certified.

**Evidence provenance:** `6769.jpg`, `6770.jpg`, `6771.jpg`, `6772.jpg`, `6773.jpg`, `6774.jpg` are owner-supplied conversation photographs; the binaries are **not committed to GitHub**.

## 18. Load C — first startup transient capture (2026-12-14)

**Source:** Hantek DSO2C10 screen photograph `6775.jpg`, supplied by the operator. **Load:** C = single nominal **470 Ω / 20 W** resistor. Previous configuration: differential Hantek HT8050 probe physically at 1/50 with matching DSO2C10 CH1 Probe 50X; not reverified from this screenshot.

| Setting / observation | Value or description |
| --- | --- |
| Scope capture mode | STOP following requested single-shot startup acquisition; capture history not independently available |
| CH1 coupling | DC |
| Horizontal scale | **100 ms/div** |
| Vertical scale | **10 V/div** |
| Sample rate / depth shown | **2.50 kSa/s**, 4 kpt |
| Trigger level shown | **10 V** |
| Pre-start output | Approximately **0 V**, visually level for several divisions |
| Post-start plateau | Approximately **62 V** from graph scale, consistent with load C DC Avg **61.89 V** observed separately (`6768.jpg`) |
| Rise character | Monotonic, initially steep, then gradually approaching the plateau; regular ripple visible after rising |
| Visible restart/hiccup or large overshoot | **Not apparent within this single photographed ~1 s window** |
| Approximate approach toward plateau | **Several hundred milliseconds, roughly 0.3–0.5 s** after the visible beginning of the rise, inferred coarsely from 100 ms/div; **not a cursor-based timing result** |

The trace clearly shows the transition from approximately zero output voltage to the expected loaded 60–62 V region, followed by smaller periodic output-voltage ripple. It **does not** show a clear overshoot above its final level or a further restart within the photographed time interval. No exact rise time to 90%, settle-to-1% time, absolute start delay from applying mains, or peak voltage can be qualified from this photo. In particular, triggering on rising output at 10 V does **not** capture the full elapsed startup delay relative to mains energization; the pre-trigger flat segment alone is not a measurement of mains-to-output delay.

At **100 ms/div and 2.50 kSa/s**, this capture cannot exclude fast switching overshoots, very brief voltage spikes or startup anomalies outside the recorded interval. For a more detailed startup characterization, repeat at a suitable shorter timebase and use scope cursors to mark 10% and 90% rise thresholds or to quantify the settling interval, maintaining the verified differential measurement setup. A later longer-period check may still be useful for restart detection.

**Status:** provisional successful loaded startup in one acquisition; **not** a completed fault-protection, inrush, timing-accuracy or electrical-safety certification.

**Evidence provenance:** the conversation attachment `6775.jpg` is the available photographic evidence; no binary photo was added to the GitHub repository.

## 19. Load C — startup amplitude cursor follow-up (2026-12-14)

**Source:** Hantek DSO2C10 photograph `6776.jpg` submitted by the operator as a follow-up to the previous C startup transient (`6775.jpg`, Section 18). The captured trace remains at **100 ms/div**, CH1 **DC coupling**, **10 V/div**, STOP. No evidence of different load settings was provided; **C = single 470 Ω / 20 W nominal resistor** remains the working assumption.

Two **horizontal amplitude (Y-axis) cursors** have been placed and the scope readout states:

| Cursors/readouts | Displayed result |
| --- | ---: |
| AY | **64 V** |
| BY | **400 mV** |
| BY−AY | **−63.6 V** |

**Interpretation:** these readouts describe **manually positioned voltage cursor levels**, not a direct automatic measurement of the startup peak, output plateau, nor a startup time. The manually selected upper cursor at **64 V** need not correspond to the final trace mean; the separately measured load C mean was **61.89 V**. The rising trace again appears to approach the final loaded plateau smoothly with no clearly visible large overshoot or repeated restart during the photographed window.

**Pending for a timed startup result:** use **time (X-axis) cursors AX and BX** on the saved acquisition, selecting their intersections with the rising waveform at nominal **~6.2 V (10%)** and **~55.7 V (90%)** of the approximately **61.9 V** final level, and record **BX−AX as t10-90**. This 10–90% rise time is a different quantity from the time to settle near the final plateau and from mains-application-to-start delay. The 100 ms/div timebase enables a rough assessment; it cannot quantify fast spikes, or prove protection/compliance. A higher time-resolution repeat can be considered if a formal rise-time tolerance is needed.

**Evidence provenance:** source photo `6776.jpg` was posted in the project conversation; binary photo not committed to GitHub.

## 20. Load C — two-axis cursor startup observation (2026-12-14)

**Source:** Hantek DSO2C10 photograph `6777.jpg`, owner-supplied follow-up to the loaded C startup trace in Sections 18–19. The test condition remained the **470 Ω nominal load C** and differential output measurement path as previously documented. Scope display: **STOP**, **100 ms/div**, **10 V/div**, **CH1 DC coupling**.

| Cursor value shown | Display |
| --- | ---: |
| AX | **10 ms** |
| BX | **−356 ms** |
| Instrument displayed cursor interval | **366 ms** |
| Reciprocal interval (1/dX) | **2.732 Hz** |
| AY | **63.2 V** |
| BY | **0.000 V** |
| BY−AY | **−63.2 V** |

**Interpretation:** the scope shows a **366 ms magnitude of the selected time-cursor separation** across the initial rise and into the approximately settled plateau. The axis sign convention on the instrument's separate AX/BX fields should not be used to infer actual negative startup time; report the instrument's displayed interval magnitude. The zero-voltage cursor and ~63.2 V manually chosen upper cursor **do not** mark the waveform's standardized 10% and 90% crossings. Therefore **366 ms is not a measured 10–90% rise time, and not a mains-energization-to-output delay**. This interval may include an initial pre-rise section and a section of the plateau; timing depends on where the operator placed the cursor lines.

**Qualitative observation:** voltage rises from near zero and approaches the ~62 V operating level without a clearly visible large overshoot or a second startup attempt in the captured roughly one-second window. Some periodic ripple is visible on the final plateau. Detailed 10–90% rise-time, inrush timing, fast overshoot and all protection behavior remain unverified.

**Status:** acceptable as an initial documented startup screenshot for the prototype's bench-test stage, not as a compliance or stability qualification.

**Evidence provenance:** `6777.jpg` exists in the project conversation; binary file not committed to GitHub.

## 21. Load C — output power-off transient (2026-12-14)

**Source:** owner-provided Hantek DSO2C10 photograph `6778.jpg`, after power was switched off while the SC09-SB01-R2 remained connected to **load C = 470 Ω / 20 W nominal**. The previously documented Hantek HT8050 differential output probe (physical 1/50, matching CH1 50X) is assumed unchanged; instrument setup not independently revalidated in this photograph.

| Observation | Screen reading / qualitative result |
| --- | --- |
| Channel coupling | **CH1 DC** |
| Horizontal time base | **100 ms/div** |
| Vertical scale | **10 V/div** |
| Captured state | **STOP**, single power-down trace |
| Output before disconnection | Approximately **60–62 V** with visible ripple |
| Output after the transient | **Near 0 V** at the plotted differential J2 terminals |
| Cursor AX | **130 ms** |
| Cursor BX | **−256 ms** |
| Cursor interval (BX−AX) | **−386 ms** (magnitude **386 ms**) |
| Cursor AY | **64 V** |
| Cursor BY | **0.000 V** |
| Visible recovery/restart after drop | **Not observed within this ~1 s capture** |

**Interpretation:** A monotonic, rapidly falling output-voltage transient follows supply disconnection and approaches the displayed zero baseline. The **386 ms** reading is the chosen separation of X-axis cursors; the current cursor positions do not appear placed at defined 90% and 10% crossings. **Do not record 386 ms as the formal 90–10% fall time** or as a guaranteed full discharge time. The major falling section is visually shorter than this interval, but precise falling time requires placing X cursors at approximately **55.7 V** and **6.2 V** (90% and 10% of the ~61.9 V plateau) on the same captured trace, or an automated well-defined fall-time measurement.

**Critical scope limit:** this is a **differential output voltage J2 measurement only**. It does **not** establish safe voltage on internal capacitors or between output/PCB and earth, which may remain hazardous in this mains-referenced non-isolated driver. Do not equate plotted J2 ~0 V to a generally de-energized or touch-safe system.

**Evidence provenance:** `6778.jpg` exists as conversation-uploaded photographic evidence and is **not committed to GitHub**.

## 22. Load C — revised shutdown cursor positions (2026-12-14)

**Source:** operator-supplied photo `6779.jpg`. Continuation of output shutdown transient for SC09-SB01-R2 with **load C = 470 Ω nominal**, following Sections 21 and 20. The Hantek DSO2C10 screen shows **CH1 DC coupling**, **10 V/div**, **100 ms/div**, **STOP**.

| Screen cursor field | Displayed |
| --- | ---: |
| AX | **118 ms** |
| BX | **−232 ms** |
| BX−AX | **−350 ms** (absolute selected interval **350 ms**) |
| 1/dX | **2.857 Hz** (inverse cursor spacing only; not ripple frequency) |
| AY | **64 V** |
| BY | **0.000 V** |
| BY−AY | **−64 V** |

**Interpretation:** screenshot shows the output rapidly decreasing from the ~62 V loaded operating region to near-zero differential output and remaining there over the rest of the capture. The **350 ms** value is the cursor separation, **not an accurately selected 90–10% fall time**: one X cursor is near the onset of the decline, while the other is on the long near-zero tail rather than at the **~6.2 V (10%)** crossing. The fall appears to occupy substantially less than the full 350 ms interval. Accept this as a qualitative power-down record and a reproducible cursor-spacing observation, but **do not claim a precise discharge time or touch-safe output, let alone safe internal capacitor voltages** from this single photograph.

**Next measurements:** the planned sequence moves to accurate 10–90% startup rise-time capture, several-cycle 100 Hz period determination, high-frequency output ripple investigation and slow stability monitoring. Thermal camera and actual LED panel tests are postponed.

**Evidence provenance:** `6779.jpg` exists in the chat's uploaded evidence, not committed as a GitHub binary.

## 23. Load C — revised startup time-cursor positions (2026-12-14)

**Source:** operator-supplied Hantek DSO2C10 photograph `6780.jpg`. It captures the startup output voltage of SC09-SB01-R2 under **load C = nominal 470 Ω**, with the same Hantek HT8050 differential output probe arrangement as previously documented. Scope display: **STOP, CH1 DC, 10 V/div, 100 ms/div**, acquisition shown as **2.50 kSa/s**, 4 kpt.

| Instrument cursor field | Displayed |
| --- | ---: |
| AX | **−10 ms** |
| BX | **−282 ms** |
| BX−AX | **272 ms** (displayed magnitude) |
| 1/dX | **3.676 Hz** (inverse cursor spacing; not ripple frequency) |
| AY | **63.6 V** |
| BY | **0.000 V** |
| BY−AY | **−63.6 V** |

**Interpretation:** This is the operator's *revised manual cursor placement* around the startup rising edge and the near-steady output region. It shows a selected interval of approximately **272 ms**, but **the X cursors are not visibly both at defined 10% and 90% voltage crossings**. The first is near the onset of the rise and the second is in the leveling region; therefore **272 ms is not a qualified t10–90 rise time** nor a mains-applied-to-output startup delay. It may be used as a **descriptive cursor-interval observation** during loaded startup. The waveform rises smoothly toward approximately 62 V with visible ripple and no apparent large overshoot or repeated restart in the capture; this is a qualitative observation only.

**Status:** further cursor refinements are optional at the preliminary test-documentation stage. Planned remaining scope studies can focus on output high-frequency components, slow variations, and controlled no-load behavior only after setup review. Thermography and actual LED-panel tests remain postponed.

**Evidence provenance:** photo `6780.jpg` is available in this conversation but its binary is not committed to GitHub.

## 24. Load C — fast-output disturbance capture (2026-12-14)

**Source:** Hantek DSO2C10 screen photograph `6783.jpg` submitted by the operator. Test assumes unchanged **load C = single 470 Ω / 20 W nominal resistor** and previously documented differential Hantek HT8050 voltage probe with physical 1/50 attenuation and matching CH1 50X probe factor. **No direct independent verification of the probe setting and bandwidth mode** was made from this photo. Scope is in **STOP** state.

| Display field | Observed value |
| --- | ---: |
| CH1 coupling | **AC** |
| Vertical scale | **500 mV/div** |
| Timebase | **10 µs/div** |
| Sample rate | **25.00 MSa/s** |
| Memory depth | **4 kpt** |
| Automatically displayed peak-to-peak voltage | **1.16 Vpp** |
| Automatically displayed frequency | **384.62 kHz** |
| Channel bandwidth limiting | **Not explicitly displayed**; prior operator setup was BW limit OFF |

**Observations:** The trace has a slowly varying baseline with intermittent, narrow, both-polarity excursions of unequal size. The **1.16 Vpp** reading is the peak-to-peak range of **this particular fast time-window acquisition**, including narrow spikes and any measurement pickup; it is **not the output's 100 Hz ripple amplitude**, which was measured separately on C at approximately **3.50 Vpp** using 2 ms/div. Peak-to-peak values from different bandwidths/time windows are not simply additive.

**Instrument caveat:** the automatically calculated **384.62 kHz** frequency is **not accepted as a measured switching frequency**, because the narrow excursions do not show clearly consistent periodic timing and the auto frequency algorithm may trigger on spikes/noise. The HF signal cannot yet be attributed uniquely to driver switching: cable/probe coupling, measurement layout, ringing and instrument pickup may contribute. Do **not** infer a conducted-EMI compliance result from this screen.

**Recommended immediate follow-up while scope is available:** keep the same load/probe arrangement, **CH1 AC, 500 mV/div, 10 µs/div** and enable **20 MHz CH1 bandwidth limit**. Save the resulting screenshot and Pk-Pk for **BW ON vs original BW OFF comparison** if the original bandwidth setting is confirmed. After that, obtain a second fast capture with a stable edge trigger or finer timebase to determine whether spikes show consistent periodic timing. Do not ground any output node with the oscilloscope chassis; use the differential probe as already configured.

**Safety scope:** The SC09 LED output remains **mains-referenced and non-isolated**, despite the ~62 V differential operating voltage. Only operate through the approved protected setup with output probe connected before energizing; avoid contact with uninsulated conductors and equipment grounds.

**Provenance:** `6783.jpg` exists as a conversation attachment, not uploaded as a binary file to GitHub.

## 25. Load C — fast-output trace with 20 MHz bandwidth limit (2026-12-14)

**Source:** operator-supplied Hantek DSO2C10 photograph `6784.jpg`, under load C (single nominal 470 Ω / 20 W) using the existing high-voltage differential probe measurement path. Channel display explicitly shows **AC**, **BW** (bandwidth limit ON), **500 mV/div** and **10 µs/div**. The previously documented HT8050 physical 1/50 attenuation and DSO CH1 50X scaling are assumed unchanged; not independently visible together on this photo.

| Scope field | Observed value |
| --- | ---: |
| CH1 coupling | **AC** |
| Channel BW setting | **ON** (20 MHz limit selected by operator) |
| Horizontal time base | **10 µs/div** |
| Vertical scale | **500 mV/div** |
| Sampling / record | **25.00 MSa/s**, 4 kpt |
| Peak-to-peak fast-window voltage | **700 mVpp (0.70 Vpp)** |
| Automated frequency indication | **82.78 kHz** |
| Scope state | **STOP** |

**Comparison to the preceding load C fast-timebase photograph `6783.jpg` (Section 24):** that prior capture, taken with bandwidth limiting intended OFF but not explicit in the on-screen readout, displayed **1.16 Vpp** and an unstable automatic frequency of **384.62 kHz**. The latest capture gives **0.70 Vpp**, an arithmetic difference of **0.46 Vpp** and **39.7% lower displayed peak-to-peak amplitude**. Since the operator reports irregular, intermittently varying spikes and captures are non-simultaneous, **this difference cannot be assigned uniquely to filtering or used to quantify >20 MHz spectral content**.

The on-screen automatic frequency **82.78 kHz is not accepted as a switching-frequency measurement** because the pulse spacing is visibly nonuniform, and the detector may follow arbitrary excursions. Neither amplitude is a statistically characterized worst-case spike value, or a conducted-EMI compliance result.

**Next work without thermal camera or LED panel:** measure the output DC mean/min/max under a longer observation using the differential probe with unchanged resistive load and power-meter readout; ideally note both start and end readings under controlled time stamps. An additional controlled, isolated no-load/OVP study would require an independently reviewed test fixture, stop thresholds and emergency isolation, and should not be inferred safe from prior DMM readings. Thermography remains pending.

**Evidence provenance:** `6784.jpg` supplied in conversation; binary photo not committed to GitHub.

## 26. Load C — preliminary slow-timebase stability screen (2026-12-14)

**Source:** Hantek DSO2C10 photograph `6785.jpg`, user-provided. **Load:** C = 470 Ω / 20 W nominal, as in previous tests. Output measured with the existing Hantek HT8050 differential probe configuration (physical 1/50, matching CH1 50X), assumed unchanged, not independently validated from this photograph.

| Display field | Recorded value |
| --- | --- |
| CH1 coupling | **DC** |
| Vertical scale | **5 V/div** (not the earlier proposed 10 V/div) |
| Horizontal timebase | **1 s/div** |
| Sample rate | **250.00 Sa/s** |
| Memory setting | **4 kpt** |
| Automatic Pk-Pk | **3.2 V** |
| Automatic Freq | **50.00 Hz** (not accepted as a verified ripple frequency) |
| Acquisition/trigger status | **ARM** (FPGA acquiring pre-trigger data) |
| Trigger level | **30 V** |

**Visual interpretation:** a relatively horizontal, thick band lies near the previously measured ~62 V output level. In the portion visible on this screen there is **no evident large output collapse or restart**. There is a modest apparent vertical drift across the horizontal span; screen geometry is insufficient to quantify or isolate it from sampling, fluctuations and instrument behavior. No independently measured synchronized input power or external thermal condition accompanies this photograph.

**Critical limitation:** `ARM` is **not** the same as a completed **STOP** acquisition, nor proof that a fresh triggered record spanning 30 s was captured. Per the Hantek DSO2000 manual, `ARM` indicates FPGA pre-trigger acquisition; `STOP` indicates completed/ceased acquisition and `ROLL` indicates active scrolling. At **1 s/div**, the visible graticule represents roughly **10 s** horizontally, not a fully documented 30-second history. Further, **250 Sa/s** is too sparse to reliably quantify a ~100 Hz ripple waveform or isolated high-frequency excursions: the displayed **50.00 Hz** auto reading is not taken as evidence that the actual mains-related 100 Hz modulation changed frequency. The **3.2 Vpp** is a value captured at this low-sample-rate/timebase, not an accepted ripple specification.

**Recommended completion of long-term check:** leave the differential probe and 470 Ω load connected via the guarded fixture; put the scope in continuous **RUN** with trigger mode **AUTO** rather than armed single-shot acquisition, set about **5 s/div** (or select **ROLL** acquisition, available at timebases ≥100 ms/div), observe approximately **30–60 s**, and take a **STOP** screenshot. At such slow timebases use the capture only to detect relatively large, sustained drops, shutdown/restarts or drift; it may miss brief transients. For a sensitive dropout check use a separate suitably triggered event capture with higher sampling rate.

**Provenance:** `6785.jpg` exists in the conversation uploads; no binary uploaded to GitHub.

## 27. Load C — long-timebase output stability screenshot (2026-12-14)

**Source:** owner-uploaded photograph `6786.jpg` of Hantek DSO2C10 after the previously requested longer observation. Assumed unchanged load **C = 470 Ω nominal**, output measured using the previously installed Hantek HT8050 differential probe (physical 1/50 with scope CH1 Probe 50X). Exact unchanged probe settings not independently shown.

| Screen field | Recorded value |
| --- | ---: |
| CH1 coupling | **DC** |
| Vertical scale | **5 V/div** |
| Horizontal time base | **5 s/div** |
| Sampling rate | **50.00 Sa/s** |
| Record depth | **4 kpt** |
| Scope state | **STOP** |
| Automatically displayed peak-to-peak voltage | **3.2 V** |
| Automatically displayed frequency | **0.06 Hz** |

**Visual result:** The displayed signal remains in the vicinity of the previously measured load-C **~61.89 V** plateau, with several slow variations across the photographed time window, and **no large collapse to zero or obvious restart is visible**. Approximately **5 s/div** across the visible graticule corresponds to an observation window on the order of **tens of seconds** (approximately **50 s at ten conventional horizontal divisions**), but the total elapsed wall-clock monitoring time cannot be independently established from this photograph.

**Aliasing limitation:** At **50 samples/s**, the Nyquist limit is only **25 Hz**. The previously observed approximately **100 Hz mains-related output ripple** cannot be faithfully represented here; a **0.06 Hz** automatic readout and smooth long-period oscillations can arise from aliasing or auto-measurement algorithms and **must not be interpreted as a verified physical 0.06 Hz output oscillation**. Also, the displayed **3.2 Vpp** is not a robust measure of true low-frequency variation or of high-frequency ripple at this sampling rate. Do not equate the slow trace width with a guaranteed long-term voltage regulation limit.

**Conclusion:** This is a useful **qualitative long-timebase stability screen** showing no obvious complete shutdown/restart over the captured window. It does **not** exclude shorter output collapses, require exact clock-stable ripple or establish thermal steady-state operation.

**Next stage:** report A/B/C basic DC output, input power, ripple, startup, power-off and fast-output spike observations as complete for the initial bench pass, with thermography and actual LED-panel tests deferred. Any subsequent 30-second high-sensitivity dropout or slow-drift test should use a sampling method that avoids aliasing and records appropriate min/max or event-triggered dropouts.

**Provenance:** `6786.jpg` is conversation photo evidence; binary is not uploaded to GitHub.

## 28. Load C — short-duration brownout watchdog (falling 45 V) (2026-12-14)

**Source:** operator chat responses on attempted scope trigger-based detection of loaded-output dropouts. The SC09-SB01-R2 supply retained **load C = nominal 470 Ω**, with the previously connected high-voltage differential probe to output J2.

**Requested trigger conditions:** DSO2C10 CH1 DC, 10 V/div, approximately 10 ms/div, Edge, **falling**, **45 V trigger level**, SINGLE SEQ. When monitored by the operator the scope reportedly **remained armed without producing a triggered waveform**; the operator subsequently confirmed that the procedure **"works"**, allowing progression to the next test. **The exact duration of the ARMED interval and all settings were not independently verified from a screen photo**, so a full 60-second test must not be certified from the statement alone.

**Interpretation:** No large differential output fall crossing the user-set **45 V descending trigger threshold** was observed by the oscilloscope while it was awaiting the specified trigger, **assuming the scope was correctly armed and trigger settings remained as described**. This is a useful *qualitative non-event observation* only: it does not rule out smaller dips, intervals before or after monitoring, missed high-frequency events or setup errors. No waveform or time-stamped event log was recorded.

**Next study:** determine the ~100 Hz output ripple frequency using **manual time cursors spanning several successive periods** on a clear AC-coupled trace. The earlier automatic-frequency indications of ~110 Hz on B/C and ~100 Hz on A require verification. Suggested setup: remain on same load, CH1 AC, ~1 V/div, 5 ms/div, bandwidth limit ON, time cursors across e.g. four peaks, convert measured interval to frequency. Keep test load and high-voltage differential probe arrangement unchanged.

**Evidence provenance:** operator confirmation is within the conversation only; no new oscilloscope photo was supplied for this specific 45-V armed condition.

## 29. Load C — manual ripple-period cursor verification (2026-12-14)

**Source:** operator-uploaded Hantek DSO2C10 photograph `6787.jpg`; SC09-SB01-R2 under **load C = single 470 Ω nominal**, measured at the DC-output terminals with previously documented Hantek HT8050 differential probe physical 1/50 attenuation and CH1 50X probe factor (not independently reverified from this photo).

| Setting or measured quantity | On-screen value |
| --- | ---: |
| CH1 coupling | **AC** |
| BW limit | **ON** (screen shows BW) |
| Vertical scale | **1 V/div** |
| Horizontal timebase | **5 ms/div** |
| Sampling / record length | **50.00 kSa/s, 4 kpt** |
| Acquisition | **STOP** |
| Cursor AX | **17.5 ms** |
| Cursor BX | **−11.9 ms** |
| Displayed BX−AX | **−29.4 ms** (absolute span **29.4 ms**) |
| Displayed 1/dX | **34.014 Hz** |
| Number of periods between selected waveform peaks | **3 full periods** |
| Derived individual period, from the cursors | **9.8 ms** (29.4/3) |
| Derived fundamental frequency, from cursors | **102.04 Hz** (3/0.0294 s) |
| Independently auto-displayed frequency on this waveform | **100.20 Hz** |
| Auto-displayed peak-to-peak AC voltage | **3.2 Vpp** |

**Interpretation:** the scope's displayed **34.014 Hz** is **1/(29.4 ms)** across **three** ripple periods, not the physical ripple fundamental. Multiplying by the number of cycles gives **102.04 Hz**, close to the auto frequency **100.20 Hz** and the **100 Hz** mains-double-frequency expectation. Manual cursor placement at imperfect peaks and finite scale can reasonably account for the difference; this is not a traceable frequency tolerance measurement. The newer **3.2 Vpp** is an additional sampled AC ripple amplitude under the listed 1 V/div, 5 ms/div and BW ON settings; it does not erase the earlier C AC capture of 3.5 Vpp at 500 mV/div.

The corrected manual-period evidence supersedes interpreting automatic ~110 Hz from the earlier C ripple capture as evidence of a true fundamental frequency shift. Existing load A captures near 100 Hz are consistent. The B automatic frequency from its earlier noisy acquisition still has no independent manual-cursor verification.

**Status:** load C ~100 Hz ripple periodicity is verified to first-prototype bench-test level. Still pending: thermography, actual LED panel, comprehensive no-load and safety/EMC assessment. All recorded electrical findings remain preliminary.
**Evidence provenance:** photo `6787.jpg` exists in the conversation but is not uploaded as a binary file to GitHub.

## 30. Load C — direct output DC current (2026-12-14)

**Source:** user-submitted photograph `6788.jpg`, showing a UNI-T **UT61E+** digital multimeter displaying **0.132 A** and the **DC** indicator. The user had just been asked for a direct, in-series output current reading of the SC09-SB01-R2 at **load C = nominal 470 Ω / 20 W**, and the subsequent photo is provisionally associated with this test condition. The photo does **not** show the multimeter lead jacks or actual test connections, so correct series insertion and meter burden/accuracy are not independently verifiable.

| Quantity | Value | Evidence / method |
| --- | ---: | --- |
| Displayed current | **0.132 A DC (132 mA)** | UT61E+ `6788.jpg` |
| Previously measured output average voltage | **61.89 V DC** | Separate Hantek DSO2C10 photograph `6768.jpg`; not measured simultaneously |
| Current estimated from nominal load | **131.68 mA** | 61.89 V ÷ 470 Ω |
| Difference measured vs nominal current estimate | **0.24%** | Derived |
| Output power estimated by cross-sample U×I | **8.169 W** | 61.89 V × 0.132 A; **not synchronous** |
| Earlier input active power for load C | **9.3 W** | UNI-T UT230B-EU photo `6770.jpg`; not synchronous |
| Indicative conversion ratio | **87.8%** | Estimated Pout / earlier Pin |
| Effective resistor value if U and I were simultaneous | **468.86 Ω** | Diagnostic only; **do not claim a measured resistance** |

**Interpretation:** Measured DC current **132 mA** agrees closely with the design current (~133.4 mA nominal) and with the **131.68 mA** expectation from the previously observed output voltage and the nominal **470 Ω** resistance. Relative to the nominal 470 Ω calculation the difference is about **0.24%**, but instrumental resolution, load tolerance, meter burden voltage, and the lack of simultaneous voltage/current capture prevent an uncertainty-qualified result.

The resulting **8.17 W output** and **~87.8% indicative conversion ratio** are estimates, not simultaneously verified efficiency measurements. The earlier **61.89 V RMS** reading was taken without independently verified identical meter loading; after inserting an ammeter in series, obtain a fresh output voltage reading at the same operating point and an input-power reading for a more defensible efficiency value.

**Safety/connection scope:** This is a mains-referenced non-isolated LED driver. The displayed current reading alone cannot verify correct wiring; the ammeter must be in series only, never shunting output J2 terminals, and the measurement fixture must remain guarded and de-energized for reconnection.

**Evidence provenance:** photo `6788.jpg` was supplied in the conversation but the binary is **not committed to GitHub**.

## 31. Load C — closely timed I/O power observations (2026-12-14)

**Sources:** Six owner-provided images `6789.jpg` through `6794.jpg`, described by the operator as recorded in **the same moment**; Hantek DSO2C10 voltage capture, UNI-T UT61E+ DC current display and UNI-T UT230B-EU input-power meter screens. **Load:** C = single nominal **470 Ω / 20 W** resistor. Previously documented Hantek HT8050 differential output probe (1/50 physical, CH1 50X) is assumed unchanged; exact physical meter connections are not visible in these instrument display photographs.

| Direct observation | Displayed result |
| --- | ---: |
| Output voltage Avg (Hantek DC) | **60.32 V** |
| Output voltage RMS in the same scope record | **60.32 V** |
| Scope local-window Vmin / Vmax | **59 V / 62 V** |
| Scope local-window peak-to-peak | **3.0 Vpp** |
| Output current DC (UT61E+) | **0.131 A (131 mA)** |
| Input real power (UT230B-EU) | **9.2 W** |
| Input voltage RMS | **238.5 V AC** |
| Input current RMS | **0.043 A (43 mA)** |
| Power factor | **0.89** |

**Scope configuration:** DC, **25 V/div**, **200 µs/div**, 1.25 MSa/s, 4 kpt, AUTO. Thus the visible roughly **2 ms** time window covers only part of the established approximately **10 ms period** of the mains-derived ~100 Hz output ripple. Consequently **60.32 V Avg is a short-window average, not a fully cycle-averaged output voltage**. It is not directly interchangeable with the earlier ~61.89 V from a longer window. The displayed **3.0 Vpp** also belongs only to that short window.

### Indicative, cross-instrument calculations

- **Pout ≈ Uout × Iout = 60.32 V × 0.131 A = 7.902 W.**
- **η ≈ Pout / Pin × 100% = 85.9%.** Provisional, not qualified efficiency.
- **Pin−Pout ≈ 1.30 W**, tentative loss estimate.
- **Input apparent power ≈ 10.255 VA**; **apparent power × PF ≈ 9.127 W**, close to the observed 9.2 W within rounding/sequential readings.
- **Voltage/current implied equivalent resistance ≈ 460.46 Ω**, about **-2.03%** versus the 470 Ω nominal. This is diagnostic only; the true resistor value and series ammeter burden were not separately characterized.

**Qualification:** The operator states these readings are effectively simultaneous, but the instruments are not synchronized and the 200 µs/div voltage capture does not average a full output-ripple cycle. Therefore **85.9% is a first estimate**, not a final certified result. For a stronger one-point efficiency figure, preserve the current 470 Ω test fixture and in-series current sensing, change only the Hantek **DC timebase to 5 ms/div** (approximately five full ripple cycles visible), and record output **Avg** together with UT61E+ current and UT230B-EU real input power. Use correctly rated differential measurement and the guarded setup as before; no rewiring while energized.

**Evidence:** The photos `6789.jpg`–`6794.jpg` are accessible in the project conversation; their binary contents were not committed to this GitHub report.

## 32. Load C — revised multi-cycle output mean and efficiency estimate (2026-12-14)

**Source:** user-provided Hantek DSO2C10 screen photograph `6795.jpg`, recorded directly after the same-session power input/output readings in Section 31. SC09-SB01-R2, **load C = 470 Ω nominal**, with previously connected Hantek HT8050 differential probe physical 1/50 attenuation and scope CH1 probe compensation 50X, presumed unchanged and not independently verified from this photo. The in-series output ammeter and input wattmeter readings were provided **immediately before**, not proven perfectly synchronous with this revised voltage acquisition.

| Scope setting or readout | Value on user photograph |
| --- | ---: |
| CH1 coupling | **DC** |
| Vertical scale | **25 V/div** |
| Timebase | **5 ms/div** |
| Sampling / record | **50.00 kSa/s**, 4 kpt |
| Acquisition | **AUTO** |
| Output voltage Avg (multiple ~100 Hz periods) | **61.41 V** |
| Output voltage RMS | **61.42 V** |
| Displayed Vmin / Vmax | **59 V / 64 V** |
| Displayed Pk-Pk | **5 V** |

With 5 ms/div and ~10 horizontal divisions, the view covers approximately **50 ms** = **five mains-related ~100 Hz ripple cycles**, giving a more representative DC mean than the **200 µs/div ~2 ms** local-average reading **60.32 V** in Section 31.

**Supplementary preceding instrument readings**, assumed reasonably unchanged over this short time interval: UNI-T UT61E+ **Iout = 0.131 A DC**; UNI-T UT230B-EU **Pin = 9.2 W active**, **Vin = 238.5 V RMS**, **Iin = 0.043 A RMS**, **PF = 0.89** (Section 31).

### Revised estimated efficiency

- **Pout ≈ Uout(avg) × Iout(avg) = 61.41 V × 0.131 A = 8.04471 W ≈ 8.04 W**.
- **η ≈ Pout / Pin = 87.44% ≈ 87.4%**, still preliminary because the input power and DC current were measured in the preceding moment and the instruments were not synchronized.
- **Pin−Pout ≈ 1.16 W**, an indicative electronics-plus-measurement discrepancy.
- **R inferred from separate voltage/current averages ≈ 468.78 Ω**, consistent with the **470 Ω nominal** resistor and its tolerance.
- Independent resistor-model power crosscheck using the nominal resistance and DSO RMS voltage: **P ≈ (61.42 V)^2 / 470 Ω = 8.03 W**; this comparison does not account for actual resistor tolerance, meter burden or its thermal drift.

**Important Pk-Pk qualification:** on the **25 V/div** vertical scale, the 5 V span is a fraction of one division and can be affected by fast spikes, noise and the meter's peak-finding algorithm. It is not a robust replacement for earlier **AC-coupled, finer-scale 3.2–3.5 Vpp** 100 Hz ripple captures; to characterize that ripple precisely, use **CH1 AC, ~0.5–1 V/div, 5 ms/div** and retain same HT8050 differential measurement path.

**Interpretive conclusion:** approximately **8 W / 131 mA** delivered to nominal load C at about **61.4 V DC**, with **~87.4% preliminary power-conversion efficiency** under the measured 238.5 V mains condition. This is a credible initial performance result but is **not a traceable efficiency certification**. A fully synchronized power measurement over full ripple cycles would be required for a high-precision value.

**Evidence provenance:** photo `6795.jpg` exists in the conversation but the binary is not uploaded to the GitHub repo.

## 33. Load B — direct ammeter display and potential branch-only measurement (2026-12-14)

**Source evidence:** Six user-uploaded photographs in conversation, `6797.jpg` (Hantek output voltage), `6796.jpg` (UNI-T UT61E+ DC current), `6798.jpg` (UNI-T UT230B-EU input active power), `6799.jpg` (PF), `6800.jpg` (input voltage), and `6801.jpg` (input current). The operator was conducting follow-up **load B: nominal 470 Ω in parallel with 10 kΩ** and had been asked to connect the DC ammeter **in series with the entire external load before the parallel branch**. The instrument face photos **do not show the actual series-current insertion point** or confirm resistor branch continuity. The readings are from one operator-submitted photo group, not synchronized high-accuracy instrumentation.

| Parameter | Displayed result |
| --- | ---: |
| Hantek CH1 output Avg | **58.84 V DC** |
| Hantek CH1 output RMS | **58.86 V** |
| Hantek CH1 min/max | **57.2 / 60.8 V** |
| Hantek CH1 displayed Pk-Pk (DC-coupled) | **3.6 Vpp** |
| Hantek CH1 settings | DC coupling, **10 V/div**, **5 ms/div**, 50.00 kSa/s, 4 kpt, AUTO; differential probe setup from preceding sessions assumed unchanged |
| UNI-T UT61E+ DC current display | **0.125 A (125 mA)** |
| UNI-T UT230B-EU input real power | **8.9 W** |
| Input power factor | **0.89** |
| Input RMS voltage | **238.0 V AC** |
| Input RMS current | **0.042 A (42 mA)** |

### Key wiring ambiguity — do not claim a measured 125 mA total output current

At the photographed average voltage **58.84 V**, Ohm's law for the **nominal individual resistor branches** predicts:

- Current through **470 Ω only**: **125.19 mA**.
- Current through **10 kΩ only**: **5.88 mA**.
- **Total current** if both parallel legs are connected: **131.08 mA**, corresponding to nominal **448.90 Ω** equivalent resistance.
- The UT61E+ reads **125 mA**, almost exactly the **470 Ω branch-only** predicted **125.19 mA**. This strongly suggests one possibility: the ammeter was placed **within the 470 Ω leg**, rather than in the common lead ahead of both resistor legs. An alternative is that the **10 kΩ branch was disconnected/not participating** or the meter reading is otherwise incorrect. **These possibilities cannot be distinguished without inspecting/confirming the real physical wiring with the system de-energized.**

**Efficiency is therefore unresolved for this photo group.** If the displayed 125 mA were the correctly measured **total** output current, a naive Pout=58.84 V×0.125 A gives **7.355 W** and efficiency **82.6%**, **but** this may ignore the unmeasured 10-kΩ leg and must **not** be reported as a confirmed actual load-B efficiency. **Conditional on both nominal resistors actually being in parallel and their values being accurate**, the resistive power can instead be estimated from **Vout RMS²/R_eq = (58.86 V)²/448.90 Ω = 7.718 W**, giving **86.7% indicative efficiency** versus 8.9 W. This latter figure is **model-derived, not a confirmed total-current measurement**; actual resistance and uncertainty still matter. The earlier preliminary B ratio 87.9% is likewise not a direct instrument-grade efficiency measurement.

Input crosscheck from rounded values: **238.0 V × 0.042 A × 0.89 = 8.896 W**, consistent with the displayed **8.9 W**.

**Next step:** Keep the circuit de-energized and confirm the UT61E+ current connection is in the **common output current lead ahead of both 470 Ω and 10 kΩ branches** (not in just the 470 Ω leg), verify both resistors actually participate, and record a photograph of the full terminal wiring. Only then repeat the total-output-current and full-period voltage/power readings as needed. Do not reconnect instruments or loads while powered; this is a mains-referenced non-isolated SC09 driver.

**Evidence provenance:** Six images supplied in conversation; binary photo files are not included in this repository report.

## 34. Load B — corrected total-current measurement (2026-12-14)

**Source:** six replacement operator photographs, `6802.jpg` through `6807.jpg`, supplied immediately after the operator stated **"poprawione"** to resolve the preceding Section 33 current-branch ambiguity. **Load B = 470 Ω in parallel with 10 kΩ nominal, R_eq ≈ 448.90 Ω.** Connection topology is consistent with the new readings but exact meter wiring is not visible in these instrument-screen photographs.

| Parameter | Corrected measured indication |
| --- | ---: |
| Hantek DSO2C10 CH1 DC mean, 5 ms/div, 10 V/div | **59.02 V** |
| Hantek output RMS | **59.03 V** |
| Hantek output Vmin / Vmax | **57.6 / 60.8 V** |
| Hantek displayed output Pk-Pk | **3.2 Vpp**, DC-coupled at 10 V/div; approximate |
| UNI-T UT61E+ DC output ammeter | **0.132 A (132 mA)** |
| UNI-T UT230B-EU input active power | **8.9 W** |
| UNI-T UT230B-EU input power factor | **0.89** |
| Input RMS voltage | **237.1 V AC** |
| Input RMS current | **0.042 A (42 mA)** |

**Calculations:** From displayed Uavg and Iout, **Pout ≈ 59.02 × 0.132 = 7.79064 W ≈ 7.79 W**. From displayed real input power, **estimated η ≈ 7.79064/8.9 = 87.54% ≈ 87.5%**; indicative loss **8.9−7.79064 = 1.10936 W ≈ 1.11 W**. **Predicted total DC branch current** if nominal resistance accurate: **59.02/448.90067 = 0.13148 A (131.5 mA)**, matching displayed **132 mA**. Input crosscheck: **237.1 × 0.042 × 0.89 ≈ 8.86 W**, consistent with displayed 8.9 W to measurement rounding. Unlike the prior 125 mA readout (Section 33), the newly displayed 132 mA is consistent with total current through the two parallel legs. Prior setup error remains a hypothesis, not a confirmed wiring diagnosis.

**Confidence:** The corrected ~87.5% is a well-supported **preliminary bench estimate**, not a traceable efficiency measurement. Output is mains-referenced and non-isolated; the scope used the previously arranged HT8050 differential output probe (probe setting assumed unchanged). Current-connection accuracy is inferred from consistency but cannot be independently established from face-only photographs. Thermal and actual LED-panel tests remain outstanding.

**Provenance:** user photographs `6802.jpg`–`6807.jpg` exist in the conversation but binaries have not been committed to the repository.


## 35. Load A — direct current and efficiency, completing A/B/C comparison (2026-12-14)

**Source evidence:** Six photographs of instrument displays submitted by the operator for **load A = nominal 470 Ω in parallel with 4.7 kΩ**: `6808.jpg` through `6813.jpg`. The operator had been instructed to place the DC ammeter in the common lead before the parallel branch as in corrected load B, but actual wiring is not visible in these instrument-facing photographs. Data are **preliminary bench indications**, not calibrated laboratory certification.

| Parameter | Displayed result |
| --- | ---: |
| Hantek DSO2C10 CH1 output Avg, DC-coupled | **56.44 V** |
| Hantek CH1 output RMS | **56.45 V** |
| Hantek CH1 output Vmin / Vmax | **54.8 / 58.4 V** |
| Hantek CH1 Pk-Pk | **3.6 Vpp** (on DC-coupled 5 ms/div, 10 V/div display) |
| UNI-T UT61E+ DC output ammeter | **0.133 A (133 mA)** |
| UNI-T UT230B-EU input active power | **8.6 W** |
| Input power factor | **0.89** |
| Input RMS voltage | **237.9 V AC** |
| Input RMS current | **0.040 A (40 mA)** |
| Wattmeter cumulative energy reading | **0.033 kWh** (lifetime/session register, **not attributable to this load A test alone**) |

**Calculations:** nominal equivalent R = **427.27 Ω**; expected current from Ohm's law 56.44 V / 427.27 Ω = **132.09 mA**, matching meter **133 mA**. Pout based on Uavg×I_DC ≈ 56.44 V × 0.133 A = **7.507 W ≈ 7.51 W**; estimated η = 7.507 W / 8.6 W × 100% = **87.3%**; implied loss ≈ **1.09 W**. Input crosscheck using rounded measurements 237.9 V × 0.040 A × 0.89 ≈ **8.47 W**, not exactly 8.6 W because displayed line current and power factor are rounded and images not perfectly simultaneous.

**Ripple indication:** 3.6 Vpp / 56.44 V ≈ **6.4% peak-to-peak voltage fraction** on nominal fixed resistive load. This is **not** an LED flicker or PstLM measurement; meter waveform extrema may include low-frequency envelope, drift and noise.

### Comparison — three nominal test loads (latest corrected available readings)

| Case | Nominal Rload | Uout average | Iout DC | Pin (active) | Pout ≈ Uavg×Idc | Indicative η |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **A**: 470 Ω || 4.7 kΩ | **427.27 Ω** | **56.44 V** | **133 mA** | **8.6 W** | **7.51 W** | **87.3%** |
| **B**: 470 Ω || 10 kΩ | **448.90 Ω** | **59.02 V** | **132 mA** | **8.9 W** | **7.79 W** | **87.5%** |
| **C**: 470 Ω | **470.00 Ω** | **61.41 V** | **131 mA** | **9.2 W** | **8.04 W** | **87.4%** |

**Interpretation:** Measured mean DC output current is 131–133 mA across three nominal resistive loading conditions and hence broadly agrees with intended ~133.4 mA output. Indicative efficiency is ~87.3–87.5% based on inexpensive instruments and rounded, not fully simultaneous output/input readings. Do not equate resistor-load results with validation for an actual LED panel: LED I-V curves, optical flicker and thermal behavior have not been tested. Likewise, low-frequency ripple observed across resistors warrants LED-current waveform verification when a representative LED string is available.

**Pending work:** thermal camera data, genuine LED panel measurements (photometric/CCT, current ripple), input-voltage range testing using an appropriately rated variable AC source, detailed abnormal/no-load behavior and qualified safety/EMC assessment. Prototype remains a non-isolated mains-referenced driver.

**Photo provenance:** `6808.jpg`–`6813.jpg` were supplied in the conversation. The image binaries are not included in this repository report.

