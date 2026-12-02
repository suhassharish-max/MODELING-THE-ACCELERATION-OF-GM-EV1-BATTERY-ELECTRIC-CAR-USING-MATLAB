# GM EV1 Battery Electric Car — MATLAB Acceleration Model

**Project:** Modeling the Acceleration of GM EV1 Battery Electric Car Using MATLAB  
**Author:** Suhas S. H.  
**Project type:** MATLAB numerical model of longitudinal vehicle acceleration

## Overview

This repository contains the MATLAB script transcribed from the project report, the original PDF report, CSV output, and plotted results. The model represents the GM EV1 motor using a constant-torque region followed by a constant-power region, and estimates longitudinal acceleration while accounting for rolling resistance and aerodynamic drag.

## Repository structure

```text
GM_EV1_MATLAB_GitHub_Repository/
├── README.md
├── .gitignore
├── code/
│   └── GM_EV1_Acceleration_Model.m
├── report/
│   └── GM_EV1_Project_Report.pdf
└── results/
    ├── data/
    │   └── simulation_results.csv
    └── figures/
        ├── acceleration_vs_time.png
        ├── velocity_vs_time.png
        ├── motor_transition_speed.png
        └── motor_torque_vs_speed.png
```

## Model parameters

| Parameter | Value | Status |
|---|---:|---|
| Maximum motor torque | 140 N·m | Given in report |
| Constant motor power | 102 kW | Given in report |
| Torque/power transition speed | 19.8 m/s (71.3 km/h) | Given in report |
| Frontal area | 1.8 m² | Given in report |
| Drivetrain coupling efficiency | 0.95 (95%) | Given in report |
| Vehicle mass | 1500 kg | Assumed in report code |
| Drag coefficient | 0.19 | Assumed in report code |
| Air density | 1.225 kg/m³ | Assumed in report code |
| Rolling resistance coefficient | 0.012 | Assumed in report code |
| Gravity | 9.81 m/s² | Assumed standard value |

## Motor characteristic

The report defines the motor operating regions as:

- Constant torque: `T = 140 N·m` for `v ≤ 19.8 m/s`.
- Constant power: `P = 102000 W` above `19.8 m/s`, with the report's stated torque relationship `T = 2756/v`.

## How to run

1. Open MATLAB.
2. Open `code/GM_EV1_Acceleration_Model.m`.
3. Set MATLAB's current folder to the repository root (the folder containing this README).
4. Run the script.

The script creates MATLAB figures and exports a CSV file. The `saveas` and `writetable` paths are relative to the repository root and write into `results/`.

## Included figures and data

- `acceleration_vs_time.png` — calculated acceleration against time.
- `velocity_vs_time.png` — calculated vehicle speed against time.
- `motor_transition_speed.png` — speed trace with the 71.3 km/h transition marker.
- `motor_torque_vs_speed.png` — idealized two-region torque characteristic.
- `simulation_results.csv` — time-series values exported by the model.

The PNG plots and CSV included here are reproducible visualizations of the algorithm in the report, generated from a Python reimplementation of that algorithm. They are **not screenshots from MATLAB**. Run the `.m` script in MATLAB to generate native MATLAB figures.

## Important modelling note

The MATLAB code on pages 15–18 of the report is reproduced in `code/GM_EV1_Acceleration_Model.m`. In the constant-torque region, the report code calculates force as `motor_torque / speed` (with a low-speed cap), and in the constant-power region as `power / speed`. Those expressions do not implement the report's separate longitudinal equation `F_t = (G/r)T` unless the relevant gear ratio and wheel radius are incorporated. The report also does not provide numerical values for `G` and `r` in the code section.

For transparency and reproducibility, this repository preserves the report's calculation rather than silently changing its method. Treat the included simulation curves as outputs of the **reported code algorithm**, not as validated real-world GM EV1 performance. A physically consistent vehicle model should use wheel tractive force based on gear ratio and wheel radius, and should be validated against a reliable EV1 data source.

## Screenshots / Simulink files

The report's pages 21–26 contain screenshot headings and placeholders, rather than actual MATLAB editor screenshots or a Simulink model. No `.slx` file was included in the uploaded material. Therefore, this repository does not fabricate screenshots or claim to include a Simulink model. Add genuine MATLAB screenshots or an actual `.slx` file if you have them.

## Software

- MATLAB (the script uses basic MATLAB plotting, arrays, loops, and `writetable`).
- No Simulink model is included in this repository.

## Suggested GitHub repository description

`MATLAB-based longitudinal acceleration simulation of the GM EV1 electric vehicle, including motor torque regions, aerodynamic drag, rolling resistance, plots, and exported results.`

## License

No license has been assigned. Add a `LICENSE` file if you want to specify reuse permissions.
