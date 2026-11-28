
# Reusable Launch Vehicle GNC & Monte Carlo Simulation

## Project Overview

This independent project explores guidance, navigation, and control (GNC) principles through a two-dimensional, physics-based Python simulation of a reusable launch vehicle.

The simulation models ascent, orbital flight, deorbit, and powered descent by integrating spacecraft dynamics, Keplerian orbital predictions, phase-dependent guidance and control logic, and stochastic performance evaluation.

In a recorded batch of 100 Monte Carlo trials, all trials satisfied the programmed terminal-state velocity and remaining-propellant criteria.

## Key Contributions

- Developed a two-dimensional flight dynamics model incorporating altitude-dependent gravity, atmospheric drag, thrust, and propellant consumption.
- Implemented phase-dependent guidance and control logic operating at 10 Hz.
- Developed apoapsis-based ascent guidance, orbital insertion logic, and periapsis-based deorbit control.
- Implemented thrust-direction control and proportional vertical-velocity feedback during powered descent.
- Developed a Monte Carlo testing pipeline incorporating randomized initial conditions and simulated sensor noise.
- Visualized flight trajectories, engine activity, remaining-propellant distributions, and terminal-condition pass rates.

## Simulation Architecture

### 1. Ascent

The ascent guidance logic estimates the predicted apoapsis using the vehicle's instantaneous position and velocity.

The commanded thrust direction transitions from vertical toward horizontal as vehicle speed increases, supporting ascent toward the target orbital altitude.

### 2. Orbital Insertion and Flight

Keplerian orbital calculations are used to estimate orbital energy, semi-major axis, eccentricity, apoapsis, and periapsis.

The orbital insertion logic compares horizontal velocity against the calculated circular orbital velocity.

### 3. Deorbit

A retrograde burn is initiated after a predefined mission elapsed time.

The burn is terminated when the predicted periapsis altitude reaches or falls below the specified threshold, allowing the vehicle to descend toward Earth.

### 4. Powered Descent

The descent controller uses rule-based thrust-direction control to reduce horizontal velocity and proportional feedback to regulate vertical velocity.

The target vertical velocity varies with altitude, approaching -2 m/s near ground level.

The controller incorporates estimated hover throttle and simulated vertical-velocity measurement noise.

## Technical Specifications

| Parameter | Implementation |
|---|---|
| Programming Language | Python |
| Libraries | NumPy, Matplotlib |
| Motion Model | Two-dimensional translational dynamics |
| Gravity Model | Altitude-dependent inverse-square gravity |
| Atmospheric Model | Exponential atmospheric density |
| Aerodynamic Model | Quadratic velocity-dependent drag |
| Numerical Integration | Forward Euler |
| Integration Timestep | 0.1 s |
| Control Frequency | 10 Hz |
| Nominal Initial Mass | 3,500 kg |
| Dry Mass | 100 kg |
| Maximum Thrust | 60,000 N |
| Specific Impulse | 400 s |
| Target Orbital Altitude | 300 km |
| Deorbit Periapsis Threshold | 40 km |
| Monte Carlo Trials | 100 |

## Monte Carlo Testing

The simulation evaluates performance under randomized initial conditions and simulated measurement noise.

Gaussian perturbations are applied to the following parameters:

| Variable | Mean Perturbation | Standard Deviation |
|---|---:|---:|
| Initial Horizontal Velocity | 0 m/s | 5 m/s |
| Initial Vehicle Mass | 0 kg | 20 kg |
| Vertical-Velocity Measurement | 0 m/s | 0.5 m/s |

The initial horizontal-velocity perturbation represents uncertainty in the vehicle's initial conditions rather than a continuous atmospheric wind model.

### Programmed Terminal-State Criteria

A trial is classified as passing when its final state satisfies all three conditions:

| Parameter | Criterion |
|---|---|
| Vertical Velocity | $v_y > -5\ \mathrm{m/s}$ |
| Horizontal Velocity | $\lvert v_x \rvert < 2\ \mathrm{m/s}$ |
| Remaining Propellant | $m_{\mathrm{final}} > m_{\mathrm{dry}}$ |

These criteria evaluate the terminal state of each simulation. They do not independently require a confirmed ground-contact event.

## Simulation Results

The following results were obtained from a recorded batch of 100 Monte Carlo trials.

| Metric | Result |
|---|---:|
| Total Trials | 100 |
| Trials Meeting Terminal Criteria | 100 |
| Trials Not Meeting Terminal Criteria | 0 |
| Terminal-Condition Pass Rate | 100% |
| Average Remaining Propellant | 97.02 kg |
| Maximum Remaining Propellant | 99.93 kg |
| Minimum Remaining Propellant | 93.51 kg |

These results apply to the modeled conditions and programmed terminal-state criteria. They do not establish physical landing reliability under real-world flight conditions.

Results may vary between executions because the simulation uses random sampling without a fixed random seed.

### Trajectory and Engine Activity Comparison

![Trajectory and Engine Activity](img/Trajectory_Comparison_and_Engine_Activity_Comparison.png)

Comparison of altitude and throttle histories for the trials with the highest and lowest remaining propellant among the passing runs.

### Remaining Propellant Distribution

![Remaining Propellant Distribution](img/Fuel_Efficiency.png)

Distribution of remaining propellant across the trials satisfying the programmed terminal-state criteria.

### Monte Carlo Terminal-Condition Pass Rate

![Monte Carlo Results](img/Monte_Carlo_Landing_Success_Rate.png)

All 100 trials in the recorded simulation batch satisfied the programmed terminal-state criteria.

## Repository Structure

```text
Monte-Carlo-Rocket-Sim/
├── README.md
├── LICENSE
├── .gitignore
├── monte_carlo.ipynb
└── img/
    ├── Trajectory_and_Engine_Activity.png
    ├── Remaining_Propellant_Distribution.png
    └── Terminal_Condition_Pass_Rate.png
```

## How to Run

### 1. Requirements

- Python 3.12 or later
- NumPy
- Matplotlib
- Jupyter Notebook or JupyterLab

Install the required dependencies:

```bash
pip install numpy matplotlib notebook
```

### 2. Clone the Repository

```bash
git clone https://github.com/roy1k-ctrl/Monte-Carlo-Rocket-Sim.git
cd Monte-Carlo-Rocket-Sim
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `monte_carlo.ipynb` and run all cells.

### 4. Enter Simulation Parameters

| Parameter | Example Value |
|---|---:|
| Maximum Mass | 3500 kg |
| Minimum Mass | 100 kg |
| Maximum Thrust | 60000 N |

The notebook executes 100 Monte Carlo trials and generates trajectory, engine activity, remaining-propellant, and terminal-condition pass-rate visualizations.

Results may vary between executions because the current implementation uses random sampling without a fixed random seed.

## Scope and Limitations

This project is an independent educational simulation intended to develop practical understanding of spacecraft dynamics, orbital mechanics, guidance and control, and numerical simulation.

The current implementation has the following limitations:

- Two-dimensional translational dynamics without explicit rotational dynamics.
- Simplified gravitational and atmospheric models.
- First-order forward-Euler numerical integration.
- Rule-based guidance and proportional feedback rather than a complete PID controller or optimal control algorithm.
- No explicit time-varying atmospheric disturbance model.
- No dedicated navigation filter or state estimator.
- Terminal-state classification without independently verified touchdown.
- Simplified handling of propellant depletion.

## Future Improvements

- Implement explicit touchdown detection and touchdown-based success criteria.
- Improve propellant depletion handling.
- Introduce higher-order numerical integration.
- Incorporate reproducible Monte Carlo sampling.
- Expand atmospheric disturbance and sensor-noise models.
- Explore more advanced guidance, control, and state-estimation algorithms.

## License

This project is distributed under the MIT License. See the LICENSE file for details.
