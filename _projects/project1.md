---
layout: project
title: Unified Category-Level Object Detection and Pose Estimation from RGB Images using 3D Prototypes
short_title: Unified Object Detection & Pose Estimation
description: A single-stage model that jointly detects objects and estimates their category-level 9D pose from RGB images.
img: assets/img/publication_preview/upose.png
importance: 1
category: research
authors: "[Tom Fischer](/)\\*, Xiaojie Zhang\\*, Eddy Ilg"
affiliations: "\\* Equal contribution"
venue: ICCV 2025
links:
  - name: arXiv
    url: https://arxiv.org/abs/2508.02157
  - name: Code
    url: https://github.com/Fischer-Tom/unified-detection-and-pose-estimation
  - name: BibTeX
    url: "#citation"
---


{% capture caption %}**Overview of our unified framework with 3D prototypes.**{% endcapture %}
{% include project_figure.liquid path="assets/img/upose/upose.jpg" alt="Overview of our unified framework with 3D prototypes" caption=caption %}

## Abstract

Understanding not only **what objects are present in an image** but also **where they are located and how they are oriented in 3D space** is a central challenge in computer vision. Traditional category-level approaches often rely on depth sensors or treat detection and pose estimation as two separate tasks.
In this work, we introduce the **first unified single-stage model** that solves both problems jointly from RGB images only. By leveraging **neural mesh models as 3D prototypes**, our method learns a shared representation for categories and establishes dense 2D–3D correspondences. Combined with a robust multi-model fitting algorithm, this allows us to detect multiple objects and estimate their **9D pose (category, size, rotation, translation)** in a single pass.

## Method

- **Feature extraction:** A frozen DINOv2 backbone with lightweight adapters encodes image features, which are then aligned with category-level prototypes.
- **3D prototypes:** Each object category is represented by a neural mesh model that encodes geometry and learned vertex features.
- **2D–3D matching:** Dense correspondences between image features and prototype vertices are established, enabling detection and pose inference.
- **Pose estimation:** Multi-model RANSAC PnP jointly detects multiple instances and estimates their initial 6D pose. A refinement stage further optimizes instance-specific size and improves accuracy.

## Results

- **REAL275 benchmark:** Improves average accuracy by 22.9% over the previous state of the art, across all scale-agnostic metrics.
- **CAMERA25 benchmark:** Achieves highest accuracy on 9 out of 11 metrics, showing strong generalization from synthetic to real data.
- **Robustness:** Maintains stable performance under common corruptions (blur, noise, compression, weather), where two-stage methods degrade significantly.

{% include project_figure.liquid path="assets/img/upose/upose_table.png" alt="Quantitative results" %}

## Citation

```bibtex
@article{fischer2025unified,
  title={Unified Category-Level Object Detection and Pose Estimation from RGB Images using 3D Prototypes},
  author={Fischer, Tom and Zhang, Xiaojie and Ilg, Eddy},
  journal={arXiv preprint arXiv:2508.02157},
  abbr={ICCV},
  year={2025},
  website={https://fischer-tom.github.io/projects/project1},
}
```

## Acknowledgments

This work was conducted at the University of Technology Nuremberg under the supervision of Prof. Eddy Ilg and supported by the DFG GRK 2853/1 "Neuroexplicit Models of Language, Vision, and Action".
