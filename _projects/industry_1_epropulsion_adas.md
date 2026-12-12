---
layout: page
title: "Marine ADAS at ePropulsion"
description: "Driver-assistance for electric boat propulsion: localization, sensor calibration and Level 1 ADAS (position hold, heading hold) shipped to 50+ vessels. <br>ePropulsion, 2022 – 2026."
img: assets/img/epropulsion/x_series_outboards.jpg
importance: 1
category: Industry
---

Four years as a robotics engineer at [ePropulsion](https://www.epropulsion.com/), building Advanced Driver-Assistance Systems (ADAS) for electric propulsion products. Boats are hard to hold still: wind, current and waves push them constantly, and many small vessels have only a single motor to fight back with.

<div class="row align-items-center" style="max-width: 720px; margin-left: auto; margin-right: auto;">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/epropulsion/x_series_outboards.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/epropulsion/smart_control_joystick.jpg" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    ePropulsion X-Series electric outboards, X12, X20 and X40 (left), and the Smart Control Joystick with dedicated Heading Hold and AnchorPoint (position hold) buttons (right). Images: <a href="https://www.epropulsion.com/products/electric-outboards/x-series">ePropulsion</a>.
</div>

### What I built

- **Localization:** C++ IMU/GPS sensor fusion with Madgwick and Extended Kalman filters, reaching ±2° heading and 3 m position accuracy, plus a regression model that estimates boat speed within ±2 knots when GPS is unavailable.
- **Sensor calibration:** a user-run, in-field magnetometer calibration with automatic turn detection and RANSAC ellipse fitting, and a runtime model that cancels heading errors caused by motor interference at high power.
- **System integration:** localization and control in ROS2 on embedded Linux at 50 Hz, with a UART protocol to the vehicle control unit linking the ADAS to the CAN-based helm display and propulsion system.

### Result

Level 1 ADAS (**position hold**, **heading hold** and omnidirectional control) shipped to **50+ vessels** via over-the-air updates, and is now offered through ePropulsion's Smart Control Joystick. The work led to [three patents](/patents/) on which I am a co-inventor.
