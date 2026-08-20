# NN-Augmented Piecewise LQR for Quadrotor Tracking

Learning-based point-to-point trajectory tracking of a quadrotor using
piecewise linearisation, Linear Quadratic Regulation (LQR), and an adaptive
two-layer neural network with Lyapunov-based sigma-modification.

**Course:** ELL8101 — Learning Based Control  
**Institution:** Indian Institute of Technology Delhi  
**Instructor:** Prof. Shubhendu Bhasin  
**Project:** End-Term Group Project

## Authors

- S A Yogeswari
- Muhammed Aslam A
- Adithya Krishna
- Govind U

## Overview

The project addresses nonlinear quadrotor trajectory tracking in the presence
of model uncertainty and external disturbances.

The proposed controller combines:

- A 12-state nonlinear quadrotor model
- Piecewise linearisation around waypoint hover equilibria
- A continuous-time LQR controller for each operating region
- A two-layer multilayer neural network (MLNN)
- Lyapunov-based sigma-modification for online adaptation
- Bounded neural-network contribution and weight clamping
- Minimum-jerk multi-waypoint trajectory generation
- Numerical integration with `scipy.integrate.solve_ivp`
- PyBullet 3-D visualisation
- Disturbance rejection evaluation

## Control Architecture

The controller uses the structure

```text
u = u_eq - K(x - x_des) - alpha_NN * f_hat(x)
```

where the active LQR gain is selected according to the nearest waypoint
operating region.

The neural-network contribution is introduced after a short warm-up period
and its weights are adapted online using a sigma-modified update law.

## Mission

The simulation uses a 38-second, five-segment minimum-jerk mission:

| Segment | Start [m] | End [m] | Duration |
|---|---|---|---:|
| 1 | (0, 0, 0) | (0, 2, 1.5) | 6 s |
| 2 | (0, 2, 1.5) | (2, 0, 1.5) | 8 s |
| 3 | (2, 0, 1.5) | (4, 2, 4.0) | 8 s |
| 4 | (4, 2, 4.0) | (0, 2, 1.0) | 8 s |
| 5 | (0, 2, 1.0) | (0, 5, 1.5) | 8 s |

## Key Parameters

- NN hidden neurons: 20
- NN output/hidden adaptation gains: 0.1
- Sigma-modification parameters: 0.02
- NN contribution scale: 0.3
- NN warm-up: 2 s
- Weight clamp: ±1
- Simulation timestep: 0.01 s
- Position-error adaptation gate: 2 m
- Disturbance interval: 10–22 s

## Results

### 3D Trajectory

![3D Flight Trajectory](results/3D_Trajectory.png)

### State Evolution

![Quadrotor State Evolution](results/state_evolution.png)

### Control Inputs

![Control Input Variation](results/control_inputs.png)

### Tracking Errors

![Position and Attitude Errors](results/error.png)

The reported simulation shows successful traversal of the five target
waypoints, bounded tracking errors, and disturbance rejection. The project
report discusses a position-error norm below approximately 0.25 m in the
reported run and attitude-error fluctuations in the 0.05–0.25 rad range.

## Repository Structure

```text
nn-piecewise-lqr-quadrotor/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── src/
│   ├── main_simulation.py
│   ├── controller.py
│   ├── neural_network.py
│   ├── piecewise_linearisation.py
│   ├── quadcopter_dynamics.py
│   └── trajectory.py
│
├── results/
│   ├── 3D_Trajectory.png
│   ├── state_evolution.png
│   ├── control_inputs.png
│   └── error.png
│
├── report/
│   └── EndTerm_ProjectReport.pdf
│
└── presentation/
    └── EndTerm_Project_Group10.pptx
```

## Installation

Python 3.11 was used for the project.

```bash
git clone https://github.com/<your-username>/nn-piecewise-lqr-quadrotor.git
cd nn-piecewise-lqr-quadrotor

python -m venv .venv
```

Activate the environment and install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the Simulation

From the repository root:

```bash
cd src
python main_simulation.py
```

The simulation launches the PyBullet visualisation and generates the
trajectory, state, control-input, and error plots.

## Important Notes

The current quadrotor model is a simulation model. The project report notes
that aerodynamic drag and detailed rotor dynamics are not included.

The PyBullet environment is primarily used for 3-D visualisation while the
controlled nonlinear dynamics are integrated numerically using SciPy.

## Documentation

The complete academic report is available in:

`report/EndTerm_ProjectReport.pdf`

The project presentation is available in:

`presentation/EndTerm_Project_Group10.pptx`

## Future Work

Possible extensions identified in the project include:

- Voronoi/hysteresis-based region switching
- Explicit rotor dynamics
- Aerodynamic drag modelling
- More rigorous treatment of switching transients
- Extension to larger waypoint sets

## Academic Project

This repository contains work completed for the ELL8101 Learning Based
Control end-term group project at IIT Delhi.
