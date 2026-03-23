# Automotive Cruise Control System Simulation

A comprehensive MATLAB implementation of a longitudinal vehicle speed control system, modeled and simulated based on the principles from Åström and Murray's "Feedback Systems".

## Overview and Architecture

This project simulates how a car's computer controls speed, compensating for environmental changes. The system uses a feedback loop structure to minimize the error between the desired speed and the actual speed.

[Image: feedback_block_diagram]
![Control Loop Architecture](images/image_1.png)

## Mathematical Model

The non-linear simulation is built upon a complete physical force balance model, taking into account the vehicle on an inclined road surface ($\theta$). The net acceleration is calculated by subtracting all resistance forces from the engine's force:

$$m \frac{dv}{dt} = F_{engine} - (F_{air\_drag} + F_{rolling\_friction} + F_{gravity})$$

Where $F_{gravity} = m \cdot g \cdot \sin(\theta)$ is a function of the hill's slope.

[Image: vehicle_on_slope]
![Physical System Forces](images/image_2.png)

*The physical dynamics are implemented in the `vehicle_update` function.*

## Key Features & Simulations

1.  **Engine Performance:** Plotting torque vs. speed curves for 5 different gears.
2.  **Open Loop Behavior:** Observing the natural acceleration of the car with a fixed 30% throttle step input.
3.  **Advanced Controllers:**
    * **State Feedback with Integral Action:** Linearization and pole-placement control.
    * **PI with Anti-Windup:** demonstrating the absolute necessity of anti-windup logic to prevent massive speed overshoots after saturation periods (e.g., steep hill climbs).
4.  **Robustness Analysis:** Testing the PI controller's performance under model uncertainty (changing vehicle mass from 1200kg to 2000kg).

## How to Run

Open the `.m` file or the interactive `.mlx` Live Script in MATLAB and run the sections to generate the analysis figures.