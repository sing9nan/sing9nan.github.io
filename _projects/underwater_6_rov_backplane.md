---
layout: page
title: "Modular Electronics Backplane"
description: "Hot-swappable backplane electronics for underwater vehicles, from multi-bus to CAN."
img: assets/img/rov/backplane/rov_electronics.jpg
importance: 6
category: Underwater Robotics
---

The electronic backplane system makes the vehicle's subsystems easier to manage. New features can be added as daughter boards without changing the main electronics, and a faulty subsystem can be isolated by simply unplugging its board, which makes debugging much easier.

### Version 1.0

The backplane provides several communication buses (I2C, UART, SPI) for the subsystems and supplies power at multiple voltage levels.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/rov_electronics.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>


### Version 2.0

Version 2.0 shortened the PCB and moved the I/O plugs to the back, freeing space at the front of the electronics compartment for a larger single-board computer and stereo cameras. It also merged the communication protocols into a single CAN bus and accepts a wider power input range (16–48 V), making it easier to move from tethered power to battery power.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/mb2.JPG" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>


### Design documents

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/back_board_sch1.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/back_board_sch2.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Version 1.0 schematics.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/mb2_sch1.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/mb2_sch2.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/mb2_sch3.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Version 2.0 schematics.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/back_board_pcb.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/backplane/mb2_pcb.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    PCB layouts for version 1.0 (left) and version 2.0 (right).
</div>
