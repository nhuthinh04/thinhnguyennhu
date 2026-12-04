---
layout: page
title: Dynamics of a 3-RRR Planar Parallel Robot
description: Kinematic and dynamic modeling and trajectory-tracking control of a planar parallel mechanism in MATLAB and Simulink.
img: assets/img/research/rrr_parallel_robot.png
importance: 6
category: Robotics and Control
giscus_comments: false
---

**Status:** Completed (10/2024 – 06/2025)  
**Affiliation:** Project XYaZ Lab, HUST

{% include figure.liquid loading="eager" path="assets/img/research/rrr_parallel_robot.png" class="img-fluid rounded z-depth-1" alt="Schematic of a 3-RRR planar parallel robot" caption="3-RRR planar parallel mechanism. Conceptual schematic, not simulation output." %}

### Problem
Parallel mechanisms offer high stiffness and accuracy, but their closed kinematic chains make dynamic modeling and control harder than for serial arms.

### Approach
- **Kinematics and dynamics.** Forward and inverse kinematics from vector-loop closure, and closed-form dynamics from the Lagrange and Newton–Euler formulations.
- **Simulation.** A multi-body model in MATLAB and Simulink to examine joint torque demand, singular configurations, and workspace.
- **Trajectory tracking.** Feedforward-plus-feedback strategies, including computed-torque control and PID, evaluated for end-effector tracking.
