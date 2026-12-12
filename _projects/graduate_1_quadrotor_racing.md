---
layout: page
title: "Autonomous Quadrotor Racing"
description: "Autonomous quadrotor racing through gates: plans a fast, collision-free path and tracks it. 30% faster laps than our baseline, flown on real hardware. <br>ECE&nbsp;484 – Principles of Safe Autonomy, UIUC."
img: assets/img/uiuc/quadrotor_hardware.gif
importance: 1
category: Graduate Projects
---

Team project for ECE 484 – Principles of Safe Autonomy at UIUC (Fall 2026), with Justin Sim and Nathaniel Christie. The goal was to fly a quadrotor through a sequence of gates as fast as possible while staying collision-free and stable.

**Project page:** [safeautonomy-illinois-students.github.io/fa26_ece484_final_project_site_team_Plankton](https://safeautonomy-illinois-students.github.io/fa26_ece484_final_project_site_team_Plankton/)

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        <video src="{{ '/assets/video/quadrotor_hardware_track1.mp4' | relative_url }}" class="img-fluid rounded z-depth-1" style="width: 100%;" autoplay loop muted playsinline></video>
    </div>
</div>
<div class="caption">
    Hardware flight: five autonomous laps through four gates in 27 s.
</div>

### Method

We first built our own baseline (A* waypoints, cubic splines, PID with feedforward), then replaced it with a three-stage hierarchical pipeline:

- **Safe flight corridors:** obstacle-aware chains of overlapping spheres built along the race route, with A* rerouting where a segment violates clearance.
- **Corridor-constrained minimum-snap trajectories:** seventh-degree polynomial optimization using GCOPTER, modified to support non-zero endpoint velocities and accelerations so the whole lap is one trajectory.
- **Model predictive control:** an MPC tracking controller (acados) in place of PID.

<div class="mt-3" style="max-width: 480px; margin-left: auto; margin-right: auto;">
    <div>
        {% include figure.liquid loading="eager" path="assets/img/uiuc/quadrotor_architecture.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    System architecture: global path and trajectory planned at start-up, then sampled and tracked in the control loop, with a safety monitor on hardware.
</div>

### Result

In simulation, the new pipeline cut lap time by **30%** and tracking error by **54%** across the three basic tracks. On hardware it flew a custom track at **5.48 s per lap**, with a hardware safety monitor for deployment.

<div class="mt-3" style="max-width: 560px; margin-left: auto; margin-right: auto;">
    <div>
        {% include figure.liquid loading="eager" path="assets/img/uiuc/quadrotor_sfc.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Safe flight corridors (spheres) and planned path for the circle track.
</div>
