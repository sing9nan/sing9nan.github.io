---
layout: page
title: "Pioneer AUV"
description: "Autonomous underwater vehicle with stereo vision and IMU navigation. IEEE SAUVC (2019, 2022)."
img: assets/img/robots/pioneer.jpeg
importance: 2
category: Underwater Robotics
---

Pioneer is an Autonomous Underwater Vehicle (AUV) developed with the [CityU Underwater Robotics Team](https://www.ee.cityu.edu.hk/~rovteam/).

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/robots/pioneer.jpeg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>


### Hardware

Pioneer is designed to perform autonomous tasks underwater. It is equipped with six Blue Robotics T-200 thrusters in a vectored configuration to achieve 6-DoF movement. A Jetson Nano runs image recognition and perception algorithms on input from a stereo camera. A hall-effect kill switch allows missions to be aborted externally for safety.

### Software

Pioneer uses ROS to communicate across nodes, which made parallel development among teammates easier and the system more robust. I developed and tuned a PID-based flight controller with orientation estimation for precise maneuvers. An OpenCV-based object detector recognizes competition props underwater, so the vehicle can perform tasks autonomously.

<div class="mt-3" style="position: relative; padding-top: 56.25%;">
    <iframe src="https://drive.google.com/file/d/1V6pTL5m1c8p9_BjOsE2Uyvdml2CMGa1m/preview" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen></iframe>
</div>
<div class="caption">
    Pioneer performing a task autonomously.
</div>


### Competitions

- [IEEE SAUVC 2019](https://sauvc.org/2019/), Singapore
- [IEEE SAUVC 2022](https://sauvc.org/2022/), Singapore
