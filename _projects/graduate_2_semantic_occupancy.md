---
layout: page
title: "3D Semantic Occupancy"
description: "Predicting a full 3D room from three camera views. <b>2nd of 23</b> in class Kaggle (0.704 mIoU). <br>CS&nbsp;498 – Machine Perception, UIUC."
img: assets/img/uiuc/occupancy_spin.gif
importance: 2
category: Graduate Projects
---

Individual final project for CS 498 – Machine Perception at UIUC (Fall 2026). Given three synchronized camera views (front-left, front, front-right) from one position in a house, the task is to predict a complete 3D semantic occupancy grid of the scene, including the parts the cameras cannot see.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/uiuc/occupancy_inputs.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Input: three RGB views of a validation scene (depth is also available).
</div>

### Method

My network extracts image features from each RGB-D view, projects them into a shared 3D voxel grid, and decodes the grid with a 3D U-Net into per-voxel semantic labels such as floor, walls, furniture, openings and appliances.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/uiuc/occupancy_completion.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Output for the same scene: ground truth (left) and my prediction (right). Hidden cells are drawn with strong outlines.
</div>

<div class="mt-3" style="max-width: 520px; margin-left: auto; margin-right: auto;">
    <div>
        {% include figure.liquid loading="eager" path="assets/img/uiuc/occupancy_spin.gif" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The same predicted room in 3D: visible cells plus my network's completion of the hidden ones.
</div>

### Result

**2nd of 23** students in the class Kaggle competition, with **0.704 test mIoU** compared to the 0.651 reference baseline.

For my other work in CS 498 – Machine Perception (LiDAR odometry, 3D object detection, point cloud segmentation, NeRF and diffusion policy), see [Machine Perception Coursework]({{ '/projects/graduate_4_machine_perception_coursework/' | relative_url }}).
