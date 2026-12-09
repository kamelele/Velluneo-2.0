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

The displayed loaded traces appear approximately horizontal **at the photographed 20 V/div scale**. At that setting it is not possible to determine the output ripple in mV or Vpp, evaluate 100 Hz modulation, quantify switching ripple or rule out brief disturbances. No start-up waveform, no load-step capture, and no triggered no-load transient record were provided.

The UT81B was used as the available oscilloscope/DMM. The actual probe topology, attenuation, instrument specification applicability and calibration status were not recorded. No electrical-safety or galvanic-isolation assessment of the bench is implied by these observations.

## 5. Missing measurements / next documented tests

1. Measure **actual isolated load-network DC resistance** for A, B and C, and record resistor tolerances and the wiring configuration, with supply disconnected and discharge verified.
2. Measure input **U_AC, I_AC RMS, real input P, apparent power and power factor** with a suitable instrument, including the actual line voltage used in these trials.
3. Record loaded output voltage ripple **Vpp / frequency**, a start-up waveform and any long-period oscillation using an appropriate differential or genuinely isolated measurement path.
4. Measure temperature rise of **U1, T1, legacy L1 (100 Ω damper), RF1, C6**, and the external 470 Ω load after a defined warm-up time.
5. Under a separately reviewed procedure, characterize open-load voltage/time behavior, OVP and automatic restart if present. No destructive fault injection is part of this first measurement record.
6. Repeat at relevant input and thermal corners if required for a later acceptance packet; do not infer 207–253 VAC qualification from these observations.

**Unrecorded conditions:** independently measured input voltage, ambient temperature, operating duration before reading, calibrated current, input power, ripple Vpp, high-speed transients, exact resistance and source video completeness. No EMI, surge, short-circuit, output safety or optical measurements were performed as part of this report.

## 6. Evidence provenance

Source files supplied in the conversation, **not uploaded to GitHub**:

| Evidence | Conversation attachment filename | Recorded observation |
| --- | --- | --- |
| Test A bench and display | `6465.jpg`, `6466.jpg` | 56.6 V DC, scope overview |
| Test B bench and display | `6468.jpg`, `6467.jpg` | 59.0 V DC, scope overview |
| Test C bench and display | `6470.jpg`, `6471.jpg` | 61.5 V DC, scope overview |
| No external load bench and video | `6475.jpg`, `6473.mp4` | Changing DC readings, sampled 66.1–75.2 V |

These filenames identify conversation evidence only; they are not links to repository artifacts. Original media must be retained separately if the report is later used as formal traceable test evidence.

## 7. Engineering status and change scope

- **New evidence:** preliminary owner-supplied output-voltage observations for four load cases, plus explicitly labeled estimates derived from them.
- **No new design qualification:** this record does not convert the earlier desk review into a measured release approval and does not establish safety, EMC, LED efficacy or OVP compliance.
- **Electrical context:** SC09-SB01-R2 is **non-isolated**, and its output is mains-referenced; instrument setup and powered-test conditions require their own documented review.
- **Changed design artifacts:** none; this addition is a Markdown measurement report only.
- **CAD/kit checks:** not run (no CAD, rule, PCB, BOM or manufacturing source changes).
- **Independent review:** not performed as part of recording the user-provided observations. No stage approval is claimed.

See [README.SB01-R2.md](../README.SB01-R2.md), [NORMAL_REVIEW.SB01-R2.md](../NORMAL_REVIEW.SB01-R2.md), [prototype-gates.SB01.json](../prototype-gates.SB01.json) and [BRINGUP_UNPOWERED.md](../release-refinement-R2/BRINGUP_UNPOWERED.md) for design basis, outstanding gates and the prior pre-power verification scope.
