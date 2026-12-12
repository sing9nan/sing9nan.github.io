---
layout: page
title: "Machine Perception Coursework"
description: "LiDAR odometry, 3D object detection, point cloud segmentation, NeRF and diffusion policy. <br>CS&nbsp;498 – Machine Perception, UIUC."
img: assets/img/uiuc/cs498/coursework_thumb.jpg
importance: 4
category: Graduate Projects
---

Homework for CS 498 – Machine Perception at UIUC (Fall 2026). The assignments covered the full perception stack, from LiDAR odometry to 3D learning and robot policies. Each was implemented and evaluated individually.

### LiDAR odometry and loop closure

Implemented SVD and RANSAC point cloud registration and ICP from scratch, and ran LiDAR odometry over an 870 m KITTI drive. Adding verified loop closure and pose-graph optimization cut trajectory RMSE from **5.71 m to 1.96 m**.

<div class="row align-items-center">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw1_input_scan.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw1_loop_closure.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Input</b> (left): one raw KITTI LiDAR scan (of 1,024), colored by height. <b>Result</b> (right): trajectory before (red) and after (blue) loop closure, against ground truth.
</div>

### 3D point cloud part segmentation

Implemented PointNet and a point Transformer for chair part segmentation on a PartNeXt subset, reaching **71.9%** and **73.7%** test mIoU, compared to 69.3% for a frozen pretrained Utonia encoder with a linear probe.

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw2_input_chairs.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw2_part_segmentation.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Input</b> (top): the raw colored point clouds of two validation chairs. <b>Result</b> (bottom): ground truth vs. point Transformer part labels for the same chairs.
</div>

### LiDAR 3D vehicle detection

Built a CenterPoint-style 3D vehicle detector on LiDAR bird's-eye-view features with a residual CNN on KITTI, reaching **73.2% BEV AP@0.5** on a drive-level held-out test split.

<div class="row align-items-center" style="max-width: 760px; margin-left: auto; margin-right: auto;">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw3_input_bev.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw3_detection.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Input:</b> LiDAR bird's-eye-view grid (max-height channel of four). <b>Result:</b> detections (cyan) and ground truth (green) on a validation frame.
</div>

### Neural radiance fields

Trained a compact NeRF on the Lego scene, reaching **24.46 dB** validation PSNR (SSIM 0.86), and extracted a textured mesh from the learned field.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        <video src="{{ '/assets/video/cs498_nerf_turntable.mp4' | relative_url }}" class="img-fluid rounded z-depth-1" style="width: 100%;" autoplay loop muted playsinline></video>
    </div>
</div>
<div class="caption">
    Held-out turntable views: ground truth (left) vs. NeRF render (right).
</div>

### Diffusion policy for manipulation

Built a low-dimensional Diffusion Policy (DDIM sampling, FiLM-conditioned U-Net) for the Push-T task, reaching an **85%** success rate over 20 fixed evaluation seeds. As a bonus, I implemented a flow-matching policy, which reached 80%.

<div class="row align-items-center" style="max-width: 760px; margin-left: auto; margin-right: auto;">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/uiuc/cs498/hw5_input_demo.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        <video src="{{ '/assets/video/cs498_diffusion_policy.mp4' | relative_url }}" class="img-fluid rounded z-depth-1" style="width: 100%;" autoplay loop muted playsinline></video>
    </div>
</div>
<div class="caption">
    <b>Input:</b> an expert demonstration; the policy observes the 9 T-block keypoints and the pusher position. <b>Result:</b> a successful rollout pushing the grey T onto the green target.
</div>

My final project for this course was [3D Semantic Occupancy]({{ '/projects/graduate_2_semantic_occupancy/' | relative_url }}).
