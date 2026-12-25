---
layout: project
title: "SLALOM: Streaming Localization And Long-term Object Mapping from Video"
short_title: SLALOM
description: A streaming RGB-only system that jointly estimates camera trajectories and builds persistent, metric-scale 3D object maps.
permalink: /projects/slalom/
img: assets/img/slalom/teaser.png
importance: 1
category: research
authors: "[Tom Fischer](/)<sup>1</sup>, Xiaojie Zhang<sup>1</sup>, Lukas Rosenberger Schmid<sup>1</sup>, Wolfram Burgard<sup>1</sup>, Cordelia Schmid<sup>2</sup>"
affiliations: "<sup>1</sup>University of Technology Nuremberg, <sup>2</sup>Inria, École normale supérieure, CNRS, PSL Research University"
venue: Preprint, 2026
# TODO: enable once the links exist, and add a "## Citation" section at the end of the page.
# links:
#   - name: arXiv
#     url: https://arxiv.org/abs/XXXX.XXXXX
#   - name: Code
#     url: https://github.com/Fischer-Tom/SLALOM
#   - name: BibTeX
#     url: "#citation"
---


{% capture caption %}**Overview of SLALOM.** A multi-view transformer predicts camera poses, amodal 3D cuboids, and semantic embeddings from short RGB video windows (left). Detections are associated with persistent object landmarks, whose repeated observations provide long-range constraints for incremental joint camera–object optimization (middle). The resulting metric-scale object map and camera trajectory are updated as new frames arrive (right).{% endcapture %}
{% include project_figure.liquid path="assets/img/slalom/teaser.png" alt="Overview of SLALOM" caption=caption %}

## Abstract

Feed-forward 3D models estimate camera motion and scene geometry from RGB video, but typically lack persistent representations of individual objects. We present SLALOM, a streaming RGB-only system that jointly predicts camera poses, amodal 3D cuboids, and semantic embeddings from short video windows. Local detections are integrated into a persistent object map, where repeated observations of the same objects introduce long-range constraints into an incremental camera–object factor graph. Joint optimization refines both camera trajectories and object geometry, allowing object mapping and localization to reinforce one another. On CA-1M, SLALOM achieves **20.7 AP<sub>15</sub>** and **14.2 AP<sub>25</sub>** for full-scene object mapping, compared with 12.3 and 8.3 for RGB Boxer, which relies on ground-truth camera poses. On ScanNetV2, it achieves **10.2 cm Sim(3)-aligned** and **16.9 cm metric SE(3)-aligned** trajectory error while maintaining a persistent object map. Ablations demonstrate that joint refinement and long-range object association improve both mapping and localization.

## Method

{% capture caption %}**Streaming object mapping pipeline.** (Left) A multi-view transformer jointly predicts camera poses, amodal 3D cuboids, and semantic embeddings from short RGB windows, with auxiliary depth supervision during training. (Middle) Geometric and semantic association matches detections to persistent landmarks, initializes new objects, and retains unobserved ones. (Right) Camera odometry and object observations form an incremental factor graph, where rediscovered landmarks provide long-range constraints for joint camera–object optimization. The refined trajectory and object map are reused in subsequent windows.{% endcapture %}
{% include project_figure.liquid path="assets/img/slalom/pipeline.png" alt="Streaming object mapping pipeline" caption=caption %}

## Results

{% capture caption %}**Full-scene object mapping on CA-1M.** Three scenes with selected RGB frames and local cuboid predictions (top), and accumulated object maps overlaid on ground-truth scene point clouds (bottom). Numbered regions link the input views to their locations in the map. Ground-truth point clouds are used only for visualization.{% endcapture %}
{% include project_figure.liquid path="assets/img/slalom/qualitative_maps.png" alt="Full-scene object mapping on CA-1M" caption=caption %}

### Full-scene 3D object mapping

Class-agnostic AP (%) of the accumulated object map. **All other methods use ground-truth camera poses**, and the RGB-D methods additionally use depth. SLALOM estimates camera poses and metric scale itself.

<div class="table-scroll" markdown="1">

| Method | Input | GT poses | CA-1M AP<sub>15</sub> | AP<sub>25</sub> | AP<sub>50</sub> | ScanNet200 AP<sub>15</sub> | AP<sub>25</sub> | AP<sub>50</sub> |
| --- | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BoxFusion | RGB-D | ✓ | <u>30.0</u> | 21.6 | 4.5 | 25.5 | 21.0 | 6.2 |
| Boxer | RGB-D | ✓ | 29.9 | <u>25.4</u> | **9.2** | <u>32.3</u> | <u>28.4</u> | **11.4** |
| MapDet3D | RGB | ✓ | 16.5 | 10.6 | 1.4 | 27.6 | 22.7 | 6.2 |
| Boxer | RGB | ✓ | 12.3 | 8.3 | 2.0 | 25.9 | 20.6 | 5.1 |
| **SLALOM** | RGB | ✗ | 20.7 | 14.2 | 3.5 | 30.1 | 20.2 | 2.6 |
| SLALOM (window Sim(3))† | RGB | ✓ | **32.7** | **26.1** | <u>8.7</u> | **42.7** | **35.1** | <u>10.1</u> |

</div>

† Diagnostic setting with ground-truth camera poses and per-window scale correction, isolating mapping quality from camera and scale errors.
{: .note }

### Camera trajectory estimation

On the 100 ScanNetV2 test scenes. ATE and FPE in cm, RPE<sub>t</sub> in cm, RPE<sub>r</sub> in degrees; FPS on a single H100.

<div class="table-scroll" markdown="1">

| Method | Sim(3) ATE ↓ | FPE ↓ | RPE<sub>t</sub> ↓ | RPE<sub>r</sub> ↓ | Metric SE(3) ATE ↓ | FPE ↓ | FPS ↑ |
|---|---:|---:|---:|---:|---:|---:|---:|
| *Visual odometry & SLAM* | | | | | | | |
| DROID-SLAM | 17.2 | 22.0 | 2.74 | 0.82 | – | – | 15.6 |
| MASt3R-SLAM | 15.5 | 14.5 | 6.27 | 1.22 | – | – | 10.0 |
| VGGT-SLAM 2.0 | 10.8 | <u>11.0</u> | 7.09 | 3.23 | – | – | 20.0 |
| CalfVO | 23.7 | 35.9 | <u>1.98</u> | <u>0.58</u> | <u>27.3</u> | <u>37.7</u> | **70.0** |
| *Streaming reconstruction* | | | | | | | |
| CUT3R | 71.9 | 81.9 | 4.62 | 1.38 | – | – | <u>18.8</u> |
| TTT3R | 31.8 | 41.6 | 5.48 | 2.03 | – | – | 17.5 |
| InfiniteVGGT | 44.3 | 45.6 | 14.40 | 5.13 | – | – | 6.5 |
| LingBot-Map | **9.3** | **9.7** | 3.31 | 0.96 | – | – | 10.8 |
| *Persistent object mapping* | | | | | | | |
| **SLALOM** | <u>10.2</u> | 13.0 | **1.68** | **0.51** | **16.9** | **17.9** | 16.0 |

</div>

SLALOM approaches the best global trajectory accuracy (10.2 vs. 9.3 cm ATE) while having the lowest relative translation and rotation errors of all compared methods — and it builds a persistent, metric-scale object map at the same time.
