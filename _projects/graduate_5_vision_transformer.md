---
layout: page
title: "Vision Transformer from Scratch"
description: "Built in PyTorch and trained on CIFAR-10 without pretraining. 8 configurations compared, 80.5% test accuracy. <br>Personal project."
img: assets/img/vit/ablation_curves.png
importance: 5
category: Graduate Projects
---

Personal computer vision project (December 2026). I built a Vision Transformer from scratch in PyTorch and trained it on CIFAR-10 without pretraining, then compared 8 configurations over 16 runs to see what each design choice contributes.

**Code:** [github.com/sing9nan/vit](https://github.com/sing9nan/vit)

### Method

The model has 2.69M parameters, with 6 encoder blocks and a patch size of 4. The attention module is unit tested against PyTorch's built-in version.

### Result

A warmup and cosine learning rate schedule raised **test accuracy from 78.1% to 80.5%** (each a mean of two seeds).

The configurations were compared on **validation accuracy**, against a 77.9% baseline:

- **Warmup and cosine schedule:** +2.6 points, likely because smaller steps late in training let the model settle.
- **Without augmentation:** −9.7 points. With only 45,000 training images, the model needs the extra variety to generalize.
- **Without position embedding:** −8.1 points, because attention has no built-in sense of patch order.
- **Learned vs. sin-cos position embedding:** no clear difference; the gap was smaller than the variation between seeds.

<div class="mt-3" style="max-width: 560px; margin-left: auto; margin-right: auto;">
    <div>
        {% include figure.liquid loading="eager" path="assets/img/vit/ablation_curves.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Validation accuracy over training for all 8 configurations" %}
    </div>
</div>
<div class="caption">
    Validation accuracy during training for all 8 configurations. Each one changes a single thing from the baseline, and each line is the mean of two seeds. The 80.5% above is test accuracy, measured separately.
</div>

### Limitation

The final model overfits: its training loss is close to zero, but validation accuracy stops near 80%. Stronger regularization, such as dropout or more augmentation, is the next thing to try.
