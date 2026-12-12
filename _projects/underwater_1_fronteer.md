---
layout: page
title: "Fronteer ROV"
description: "Modular 6-DoF ROV for the MATE ROV International Competition (2019, 2022)."
img: assets/img/robots/fronteer.jpg
importance: 1
category: Underwater Robotics
---

Fronteer is a highly modular Remotely Operated Vehicle (ROV) developed with the [CityU Underwater Robotics Team](https://www.ee.cityu.edu.hk/~rovteam/) to complete tasks in the MATE ROV competition. It is equipped with eight Blue Robotics T-200 thrusters in a vectored configuration to achieve 6-DoF movement.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/robots/fronteer.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>


### Electronics

The electronics are housed in a sealed tube and use a backplane design, allowing quick swaps of different subsystems. Powerline communication (PLC) connects the ROV to the ground control station, running ROS over Ethernet.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/robots/fronteer_electronics.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Electronics enclosure with the backplane system.
</div>


### Mechanical

Fronteer has a detachable frame, and different manipulators can be mounted on the extended frame depending on the task. A pneumatic actuation system drives the manipulators, which is easier to maintain than electric alternatives.

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/robots/fronteer_exploded.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Exploded view of the frame and thruster layout.
</div>


### Competitions

- [2019 MATE ROV International Competition](https://materovcompetition.org/2019-competition-archive), Kingsport, Tennessee, USA
- [2022 MATE ROV International Competition](https://materovcompetition.org/2022-competition-archive), Long Beach, California, USA

### Technical report (2019)

<div class="mt-3">
    <object data="/assets/pdf/mate_2019_report.pdf" width="100%" height="800" type="application/pdf">
        <a href="/assets/pdf/mate_2019_report.pdf">Download the 2019 MATE ROV technical report (PDF)</a>
    </object>
</div>
