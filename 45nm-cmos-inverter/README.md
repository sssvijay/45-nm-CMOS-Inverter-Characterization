# 45 nm CMOS Inverter Characterization

A Cadence Virtuoso project documenting pre-layout schematic-level characterization of a CMOS inverter using a 45 nm technology setup.

## Project status

This repository currently documents the baseline inverter design and the measured/calculated results available so far. Power characterization, transistor sizing sweeps, and physical-design verification are planned as future extensions.

## Baseline design

| Parameter | Value |
|---|---:|
| Technology node | 45 nm |
| Supply voltage (VDD) | 1.0 V |
| NMOS width | 120 nm |
| PMOS width | 120 nm |
| NMOS channel length | 45 nm |
| PMOS channel length | 45 nm |

## Characterization results

| Parameter | Result | Method / note |
|---|---:|---|
| VOH | 0.99429 V | Read from DC transfer characteristic |
| VOL | 0.0040816 V | Read from DC transfer characteristic |
| VM | approximately 0.500 V | Approximate VTC intersection |
| VIL | 0.45053 V | Interpolated from DC derivative data |
| VIH | 0.55914 V | Interpolated from DC derivative data |
| NMH | 0.43515 V | VOH - VIH |
| NML | 0.44644 V | VIL - VOL |
| tPLH | 15.3226 ps | Cadence delay measurement; verify expression/crossing settings |
| tPHL | 14.32 ps | Cadence delay measurement; verify expression/crossing settings |
| Average propagation delay | 14.8213 ps | (tPLH + tPHL) / 2 |

> These are the values recorded during the current simulation work. The delay values should be confirmed against the final measurement expressions and 50% input/output crossings before being treated as final report values.

## Completed work

- CMOS inverter schematic and testbench.
- Transient simulation.
- DC sweep and voltage transfer characteristic (VTC).
- DC derivative calculation.
- VOH and VOL readings.
- Approximate switching threshold VM.
- VIL and VIH interpolation.
- High and low noise-margin calculations.
- Initial propagation-delay measurements.

## Pending / future work

- Output rise time (10% to 90%).
- Output fall time (90% to 10%).
- Static power at input LOW and input HIGH.
- Average power during transient switching.
- Dynamic/switching-related power estimate.
- Power-delay product (PDP).
- Transistor sizing comparison (NMOS/PMOS width sweeps).
- Layout, DRC, and LVS in the college physical-design environment.
- Parasitic extraction and post-layout simulation.
- Pre-layout versus post-layout comparison.

## Measurement conventions

- Use the same VDD, input waveform, load capacitance, transient duration, and measurement window when comparing sizing variants.
- Propagation delays should be measured between corresponding 50% input and output crossings.
- Rise time is measured from 10% to 90% of the output swing; fall time from 90% to 10%.
- For supply power, use the current through the VDD source and confirm the current sign convention. Power is interpreted as consumed power using the appropriate positive magnitude or sign-corrected current.
- Do not report pending measurements as completed or substitute estimated values for actual simulator readings.

## Suggested repository structure

```text
45nm-cmos-inverter/
├── README.md
├── schematic/
├── simulations/
│   ├── transient/
│   ├── dc-sweep/
│   └── power/
├── results/
│   ├── tables/
│   └── plots/
├── layout/
└── report/
```

## Tools

- Cadence Virtuoso
- Spectre simulator
- ViVA waveform viewer

## Notes

Add screenshots, exported plots, measurement tables, and report files as they become available. Before uploading, remove any license files, passwords, private PDK files, or other restricted technology-kit materials. Only share design data that you are permitted to publish.
