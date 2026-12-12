---
layout: page
title: "Underwater Flight Controller"
description: "Kalman-filter state estimation and PID control on an STM32 RTOS board, validated in Gazebo."
img: assets/img/mypixhawk/mypixhawk_pcb.png
importance: 3
category: Underwater Robotics
---

This project develops a controller that helps the ROV pilot drive the underwater vehicle, so the pilot can focus on mission tasks rather than manual vehicle control.

### Stage 1: Sensor fusion validation

To understand how sensor fusion works, I first prototyped a Kalman filter for orientation estimation using an Arduino and an MPU9250, analysed in MATLAB. Without filtering, the orientation estimate drifted significantly over time due to accumulated noise. The EKF removes the drift and reduces estimation noise.

<div class="row">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mypixhawk/test1.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mypixhawk/yaw1.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: test setup with a phone compass as reference. Right: raw yaw drifts, while the EKF estimate stays stable.
</div>

### Stage 2: Hardware design

I designed an embedded system with an RTOS that integrates BLDC thruster control, an IMU and external depth sensors, and ported the Kalman filter to C on an STM32.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mypixhawk/RTOS_system.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mypixhawk/mypixhawk_pcb.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: RTOS task architecture. Right: the flight controller PCB.
</div>


### Stage 3: PID control validation

Because of time constraints and the pandemic, I had no access to a swimming pool for testing. Instead, I prototyped the PID controller in Python and verified it in Gazebo simulation, using the Virtual RobotX (VRX) environment with a surface vehicle configured with vectored thrusters. The controller stabilized the vehicle in disturbed conditions.

<div class="mt-3" style="position: relative; padding-top: 56.25%;">
    <iframe src="https://drive.google.com/file/d/1Wm-bSYL4hnLtXBdCd9sYveXRUqm4ZSDO/preview" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen></iframe>
</div>
<div class="caption">
    PID stabilization under disturbance in the VRX Gazebo simulation.
</div>


### Project report

<div class="mt-3">
    <object data="/assets/pdf/flight_controller_report.pdf" width="100%" height="800" type="application/pdf">
        <a href="/assets/pdf/flight_controller_report.pdf">Download the project report (PDF)</a>
    </object>
</div>
