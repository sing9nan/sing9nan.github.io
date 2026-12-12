---
name: "Plankton: Autonomous Quadrotor Racing"
tools: [Motion Planning, MPC, Trajectory Optimization]
image: /images/uiuc/quadrotor_sfc.png
description: Safe flight corridors, minimum-snap trajectories and MPC for quadrotor gate racing. 30% faster laps and 54% less tracking error than the baseline, flown on real hardware. (ECE 484, UIUC)
---

# Plankton: Autonomous Quadrotor Racing

Team project for ECE 484 Principles of Safe Autonomy at UIUC (Fall 2026), with Justin Sim and Nathaniel Christie. The goal was to fly a quadrotor through a sequence of gates as fast as possible while staying collision-free and stable.

We first built our own baseline (A* waypoints, cubic splines, PID with feedforward), then replaced it with a three-stage hierarchical pipeline:

- **Safe flight corridors:** obstacle-aware chains of overlapping spheres built along the race route, with A* rerouting where a segment violates clearance.
- **Corridor-constrained minimum-snap trajectories:** seventh-degree polynomial optimization using GCOPTER, modified to support non-zero endpoint velocities and accelerations so the whole lap is one trajectory.
- **Model predictive control:** an MPC tracking controller (acados) in place of PID.

<img src="/images/uiuc/quadrotor_architecture.jpg" width="600">

__Results:__\
In simulation, the new pipeline cut lap time by **30%** and tracking error by **54%** across the three basic tracks. On hardware it flew a custom track at **5.48 s per lap**, with a hardware safety monitor for deployment.

<img src="/images/uiuc/quadrotor_sfc.png" width="500">\
*Safe flight corridors (spheres) and planned path for the circle track.*
