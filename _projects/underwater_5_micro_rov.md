---
layout: page
title: "Micro ROV"
description: "A sub-20 cm tethered ROV for drain-pipe inspection, on a single 4×4 cm PCB."
img: assets/img/rov/micro_rov/micro_rov.png
importance: 5
category: Underwater Robotics
---

The Micro ROV was designed for the [drain pipe inspection](https://youtu.be/74NfNVIC7gQ?si=ROAnxh4pmuXip2_a&t=71) task at the [2019 MATE ROV](https://materovcompetition.org/2019-competition-archive) competition. It has two 25 W thrusters, LEDs and an analog camera, and is tethered to the main ROV for power, commands and video. The embedded system puts an STM32 MCU, motor drivers, a power converter and an RS485 communication circuit on a single PCB smaller than 4 × 4 cm.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/micro_rov.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>


### Electronics

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/PCB.JPG" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/pcb_front.JPG" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/pcb_back.JPG" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The assembled electronics next to a coin for scale (left), and the control board front and back.
</div>


### Design documents

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/control_sch.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Control board schematic.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/cam_sch.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Camera board schematic.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/control_pcb.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rov/micro_rov/cam_pcb.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Control board (left) and camera board (right) PCB layouts.
</div>
