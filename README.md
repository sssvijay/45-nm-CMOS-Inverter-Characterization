# 45 nm CMOS Inverter: Design and Pre-Layout Characterization

Schematic design and DC/transient characterization of a static CMOS inverter in a 45 nm technology, using **Cadence Virtuoso, Spectre and ViVA**.

## Key results (VDD = 1.0 V, Wn = Wp = 120 nm, L = 45 nm)

| Metric | Value |
|---|---:|
| Switching threshold, VM | ≈ 0.495 V |
| Peak voltage gain | 18.5 |
| VIL / VIH | 0.451 V / 0.559 V |
| Noise margin low / high | 0.446 V / 0.435 V |
| tPHL / tPLH (preliminary) | 14.32 ps / 15.32 ps |
| Average propagation delay (preliminary) | 14.82 ps |

VM is estimated from the plotted VTC. Delays are pre-layout, with no explicit load capacitor.

## Design

| Schematic | Testbench |
|---|---|
| ![Schematic](schematic/inverter_schematic.png) | ![Testbench](schematic/inverter_testbench.png) |

Devices: `g45n1svt` (NMOS) and `g45p1svt` (PMOS).

## Simulation results

### Voltage transfer characteristic and supply current
![DC sweep](results/plots/dc_sweep_vtc_idd.png)

The supply current peaks near the switching point (about 0.54 µA), where both transistors conduct.

### Voltage gain
![Gain](results/plots/vtc_gain.png)

VIL and VIH are the points where |dVout/dVin| = 1, linearly interpolated from a 20 mV sweep.

### Transient response
![Transient](results/plots/transient_response.png)

## Method

1. DC sweep of Vin from 0 to 1 V for the VTC and its derivative.
2. VOH = 0.994 V and VOL = 0.004 V read from the VTC.
3. NMH = VOH − VIH and NML = VIL − VOL.
4. Transient analysis with a pulse input (50 ps rise time).
5. tp = (tPHL + tPLH) / 2.

## Repository layout

```text
schematic/       schematic, symbol, testbench
results/plots/   waveforms and gain plot
results/tables/  exported derivative data
report/          ViVA PDF exports
```

## Roadmap

- Delay, rise and fall time with a defined load capacitance
- Static, dynamic and average power; power-delay product
- PMOS width sweep for symmetric switching
- PVT corners and temperature sweep
- Layout, DRC, LVS, parasitic extraction and post-layout comparison
