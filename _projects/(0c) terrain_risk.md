---
name: Object-Guided Risk Refinement for Off-Road Traversability
tools: [Computer Vision, Open-Vocabulary Detection, Segmentation]
image: /images/uiuc/terrain_fusion.png
description: Fusing Grounding DINO and SAM obstacle masks with SegFormer terrain risk to flag unseen hazards zero-shot. (CS 543 Computer Vision, UIUC)
---

# Object-Guided Risk Refinement for Off-Road Traversability

Team project for CS 543 Computer Vision at UIUC (Fall 2026). Terrain segmentation models for off-road driving can miss small obstacles or object types they never saw in training. We studied whether object evidence makes the risk map safer.

- A SegFormer model fine-tuned on RELLIS-3D predicts per-pixel terrain risk (traversable, caution, hazard).
- **My part:** the object-guided branch. Grounding DINO detects hazards from open-vocabulary text prompts, and SAM turns the detections into obstacle masks.
- The obstacle masks are fused with the terrain risk map, so new hazard types can be flagged zero-shot without retraining.

<img src="/images/uiuc/terrain_fusion.png" width="700">\
*Ground-truth risk, Grounding DINO detections, and the fused risk map. The bottom row shows a false-positive detection.*
