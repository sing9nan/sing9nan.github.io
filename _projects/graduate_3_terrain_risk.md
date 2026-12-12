---
layout: page
title: "Off-Road Terrain Risk"
description: "Open-vocabulary hazard detection fused with terrain risk. Zero-shot transfer to RUGD: mIoU&nbsp;53.7%&nbsp;→&nbsp;58.8% vs. SegFormer alone. <br>CS&nbsp;543 – Computer Vision, UIUC."
img: assets/img/uiuc/terrain_thumb.jpg
importance: 3
category: Graduate Projects
---

Team project for CS 543 – Computer Vision at UIUC (Fall 2026). Terrain segmentation models for off-road driving can miss small obstacles or object types they never saw in training. We studied whether object evidence makes the risk map safer.

- A SegFormer model fine-tuned on RELLIS-3D predicts per-pixel terrain risk (traversable, caution, hazard).
- **My part:** the open-vocabulary hazard branch. Grounding DINO detects hazards from 12 text prompts, and SAM turns the detections into obstacle masks.
- The obstacle masks are fused with the terrain risk map, so new hazard types can be flagged zero-shot without retraining.

### Result

We tested zero-shot transfer to RUGD, a different off-road dataset: no RUGD images were used for training. On the 733 RUGD validation images, adding the hazard branch **raised mIoU from 53.7% to 58.8%**, **cut false-safe pixels by 68%** and **raised hazard recall from 77% to 95%** compared to SegFormer alone, without retraining any model.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/uiuc/terrain_rugd_fusion.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    A RUGD forest frame. SegFormer alone misses most of the tree canopy (41% marked as hazard). Grounding DINO + SAM masks recover it, raising this frame's mIoU from 16.8% to 36.4% (98% of tree pixels marked as hazard).
</div>
