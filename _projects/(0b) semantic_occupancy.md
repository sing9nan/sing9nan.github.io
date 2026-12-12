---
name: Multi-View 3D Semantic Occupancy Prediction
tools: [3D Perception, Deep Learning, PyTorch]
image: /images/uiuc/occupancy_comparison.png
description: A multi-view RGB-D network that predicts a 3D semantic voxel grid of a room. Placed 2nd of 23 in the class Kaggle competition (0.704 mIoU vs 0.651 baseline). (CS 498 Machine Perception, UIUC)
---

# Multi-View 3D Semantic Occupancy Prediction

Individual final project for CS 498 Machine Perception at UIUC (Fall 2026). Given three synchronized views (front-left, front, front-right) at one position, the task is to predict a complete semantic occupancy grid of the scene, including regions the cameras cannot see.

My network extracts image features from each RGB-D view, projects them into a shared voxel grid, and decodes the grid with a 3D U-Net into per-voxel semantic labels (floor, walls, furniture, appliances and more).

__Result:__\
Placed **2nd of 23** in the class Kaggle competition with **0.704 test mIoU**, compared to the 0.651 reference baseline.

<img src="/images/uiuc/occupancy_comparison.png" width="600">\
*Ground truth (left) vs. prediction (right) for a higher-scoring and a lower-scoring validation sample.*

__Other work in the course:__
- A center-based 3D vehicle detector on LiDAR bird's-eye-view features (KITTI), reaching 73.2% BEV AP@0.5.
- RANSAC registration and ICP from scratch for LiDAR odometry over an 870 m KITTI drive. Loop closure and pose-graph optimization reduced trajectory RMSE from 5.71 m to 1.96 m.
- PointNet and a point Transformer for chair part segmentation, reaching 71.9% and 73.7% test mIoU.
