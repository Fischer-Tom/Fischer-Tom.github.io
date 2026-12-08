---
layout: page
title: "SLALOM: Streaming Localization And Long-term Object Mapping from Video"
short_title: SLALOM
description: A streaming RGB-only system that jointly estimates camera trajectories and builds persistent, metric-scale 3D object maps.
permalink: /projects/slalom/
img: assets/img/slalom/teaser.png
importance: 1
category: research
---

**Tom Fischer**<sup>1</sup>, Xiaojie Zhang<sup>1</sup>, Lukas Rosenberger Schmid<sup>1</sup>, Wolfram Burgard<sup>1</sup>, Cordelia Schmid<sup>2</sup>

<sup>1</sup>University of Technology Nuremberg · <sup>2</sup>Inria, École normale supérieure, CNRS, PSL Research University

*Preprint, 2026*

{% comment %}
TODO: enable once the links exist.
[📄 Paper](https://arxiv.org/abs/XXXX.XXXXX){: .btn .btn-primary }
[💻 Code](https://github.com/Fischer-Tom/SLALOM){: .btn .btn-primary }
[📝 BibTeX](#citation){: .btn }
{% endcomment %}

{% include figure.liquid path="assets/img/slalom/teaser.png" title="Overview of SLALOM." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Overview of SLALOM.** A multi-view transformer predicts camera poses, amodal 3D cuboids, and semantic embeddings from short RGB video windows (left). Detections are associated with persistent object landmarks, whose repeated observations provide long-range constraints for incremental joint camera–object optimization (middle). The resulting metric-scale object map and camera trajectory are updated as new frames arrive (right).
</div>

---

## TL;DR

SLALOM turns a plain RGB video into a camera trajectory **and** a persistent map of metric-scale 3D objects, online. One network predicts cameras, amodal 3D boxes, and semantic embeddings from four-frame windows. Objects stay in the map after they leave the view, and when they are seen again — sometimes hundreds of frames later — they act as landmarks that pull the camera trajectory back into place. No depth sensor and no ground-truth camera poses are needed.

---

## Abstract

Feed-forward 3D models estimate camera motion and scene geometry from RGB video, but typically lack persistent representations of individual objects. We present SLALOM, a streaming RGB-only system that jointly predicts camera poses, amodal 3D cuboids, and semantic embeddings from short video windows. Local detections are integrated into a persistent object map, where repeated observations of the same objects introduce long-range constraints into an incremental camera–object factor graph. Joint optimization refines both camera trajectories and object geometry, allowing object mapping and localization to reinforce one another. On CA-1M, SLALOM achieves **20.7 AP<sub>15</sub>** and **14.2 AP<sub>25</sub>** for full-scene object mapping, compared with 12.3 and 8.3 for RGB Boxer, which relies on ground-truth camera poses. On ScanNetV2, it achieves **10.2 cm Sim(3)-aligned** and **16.9 cm metric SE(3)-aligned** trajectory error while maintaining a persistent object map. Ablations demonstrate that joint refinement and long-range object association improve both mapping and localization.

---

## Motivation

Recent feed-forward reconstruction models (VGGT and its streaming descendants) estimate camera motion and dense geometry directly from RGB, but their output is geometry — point clouds and depth — not *objects* with identities, extents, and semantics. Object SLAM uses objects as landmarks, but usually stitches together separately obtained detections with geometric tracking and often relies on calibrated cameras or depth. Recent 3D detectors, in turn, recover object geometry from multiple views but assume known camera poses and don't feed their observations back into localization.

SLALOM closes this loop: the same network that estimates camera motion also detects objects, and the persistent objects then help correct the camera motion.

---

## Method

{% include figure.liquid path="assets/img/slalom/pipeline.png" title="Streaming object mapping pipeline." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Streaming object mapping pipeline.** (Left) A multi-view transformer jointly predicts camera poses, amodal 3D cuboids, and semantic embeddings from short RGB windows, with auxiliary depth supervision during training. (Middle) Geometric and semantic association matches detections to persistent landmarks, initializes new objects, and retains unobserved ones. (Right) Camera odometry and object observations form an incremental factor graph, where rediscovered landmarks provide long-range constraints for joint camera–object optimization. The refined trajectory and object map are reused in subsequent windows.
</div>

**1. Local multi-view prediction.** We build on VGGT-Ω and fine-tune its aggregator, camera head, and depth head together with a two-stage deformable 3D detector on overlapping windows of four consecutive frames. For every view, the detector predicts **amodal oriented 3D cuboids** (full object extent, not just the visible part), an objectness score, and a semantic embedding aligned with SigLIP2 text embeddings of the object's category. Metric-scale supervision lets predictions from different windows live in one physical coordinate system. At inference, only RGB images are required.

**2. Persistent object association.** Detections are transformed into the world frame with the current camera estimates and matched to existing landmarks. A match is admissible only if the centers are close *and* the semantic embeddings agree; a Hungarian assignment then maximizes the number of matches and minimizes their distance. Matched detections update their landmark, unmatched detections start new ones, and landmarks that are not currently visible are **kept** — so an object can be rediscovered long after it left the field of view.

**3. Incremental joint optimization.** Camera odometry from each window and every camera–object observation become factors in an incremental factor graph, solved with iSAM2. Cuboid factors compare all eight corners and account for the 24 equivalent axis parameterizations of a box. When a landmark is re-observed after a long gap, it adds a loop-closure-like constraint that reduces accumulated drift — and the refined cameras in turn give better object estimates. Finally, landmarks are kept only if at least three distinct frames geometrically support them.

---

## Qualitative Results

{% include figure.liquid path="assets/img/slalom/qualitative_maps.png" title="Qualitative full-scene object mapping on CA-1M." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Full-scene object mapping on CA-1M.** Three scenes with selected RGB frames and local cuboid predictions (top), and accumulated object maps overlaid on ground-truth scene point clouds (bottom). Numbered regions link the input views to their locations in the map. Ground-truth point clouds are used only for visualization.
</div>

{% include figure.liquid path="assets/img/slalom/Qualitatives_supp.jpg" title="Object maps projected into individual frames." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Object maps projected into individual frames** of ScanNet (top) and CA-1M (bottom), with the assigned semantic labels. The maps cover both large structures (cabinets, beds, sofas) and small objects (cups, a computer mouse, an alarm clock). On ScanNet, the model transfers to blurrier frames from a different capture setup without fine-tuning.
</div>

---

## Results

### Full-scene 3D object mapping

Class-agnostic AP and AR (%) of the accumulated object map. **All other methods use ground-truth camera poses**, and the RGB-D methods additionally use depth. SLALOM estimates camera poses and metric scale itself; only a rigid SE(3) alignment is applied for evaluation.

<div class="table-responsive" markdown="1">

| Method | Input | GT poses | CA-1M AP<sub>15</sub> | AP<sub>25</sub> | AP<sub>50</sub> | AR<sub>15</sub> | AR<sub>25</sub> | AR<sub>50</sub> | ScanNet200 AP<sub>15</sub> | AP<sub>25</sub> | AP<sub>50</sub> |
|---|:---:|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| BoxFusion | RGB-D | ✓ | <u>30.0</u> | 21.6 | 4.5 | <u>46.0</u> | <u>39.1</u> | <u>17.8</u> | 25.5 | 21.0 | 6.2 |
| Boxer | RGB-D | ✓ | 29.9 | <u>25.4</u> | **9.2** | 37.1 | 33.8 | **19.3** | <u>32.3</u> | <u>28.4</u> | **11.4** |
| MapDet3D | RGB | ✓ | 16.5 | 10.6 | 1.4 | **65.1** | **50.8** | 15.5 | 27.6 | 22.7 | 6.2 |
| Boxer | RGB | ✓ | 12.3 | 8.3 | 2.0 | 20.4 | 16.6 | 7.6 | 25.9 | 20.6 | 5.1 |
| **SLALOM** | RGB | ✗ | 20.7 | 14.2 | 3.5 | 31.4 | 24.0 | 8.8 | 30.1 | 20.2 | 2.6 |
| SLALOM (window Sim(3))† | RGB | ✓ | **32.7** | **26.1** | <u>8.7</u> | 41.7 | 35.1 | 15.6 | **42.7** | **35.1** | <u>10.1</u> |

</div>

† Diagnostic setting with ground-truth camera poses and per-window scale correction, isolating mapping quality from camera and scale errors.

Without any ground-truth poses, SLALOM outperforms the pose-assisted RGB methods on CA-1M in AP. With window Sim(3) correction it even exceeds RGB-D Boxer (26.1 vs. 25.4 AP<sub>25</sub>). On ScanNet200, which the model never saw during training, it reaches 30.1 AP<sub>15</sub>, ahead of both RGB competitors. Performance at AP<sub>50</sub> is lower: coarse object localization transfers better than precise cuboid geometry, and our error analysis shows metric object-center depth is the main error source.

### Camera trajectory estimation

On the 100 ScanNetV2 test scenes. ATE and FPE in cm, RPE<sub>t</sub> in cm, RPE<sub>r</sub> in degrees; FPS on a single H100.

<div class="table-responsive" markdown="1">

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

{% include figure.liquid path="assets/img/slalom/stride_analysis.png" title="Trajectory accuracy under temporal subsampling." class="img-fluid rounded z-depth-1 mx-auto d-block" width="80%" %}

<div class="caption" markdown="1">
**Robustness to the input frame rate.** Sim(3)-aligned ATE on the 100 ScanNetV2 test scenes when using every *s*-th frame of the 30 Hz streams (log scale). Tracking-based odometry and SLAM methods rely on small inter-frame motion and degrade as the stride grows, while streaming reconstruction methods with a recurrent state accumulate drift over long sequences and benefit from subsampling. SLALOM, LingBot-Map, and VGGT-SLAM stay stable across strides — and SLALOM additionally builds a persistent object map. Only at the full frame rate (*s* = 1) does SLALOM's error increase, since the camera motion between frames is smaller than anything seen during training on CA-1M.
</div>

### Semantic recognition

Without any category prompts, the semantic embeddings learned for association recognize matched objects on ScanNet200 with **65.1% Top-1** and **90.0% Top-5** accuracy, on par with RGB-D Boxer (63.4% / 89.8%), which receives the category prompts and ground-truth poses.

---

## Ablations

{% include figure.liquid path="assets/img/slalom/association_gap.png" title="Effect of long-range object association on CA-1M." class="img-fluid rounded z-depth-1 mx-auto d-block" width="60%" %}

<div class="caption" markdown="1">
**Effect of long-range object association on CA-1M.** We cap the temporal gap between observations associated with the same object. Beyond the cap, reobserved objects start new tracks instead of adding long-range constraints. Allowing longer gaps improves both mapping accuracy (AP<sub>25</sub>) and camera trajectory error (ATE, metric SE(3)).
</div>

- **Mapping and localization reinforce each other.** Disabling joint refinement costs 2.8 AP<sub>25</sub> and increases metric ATE from 8.7 to 11.4 cm. Refining only the cameras or only the objects helps less than refining both.
- **Long-range association matters.** Limiting association to a 30-frame gap drops AP<sub>25</sub> from 14.2 to 10.7 and raises ATE from 8.7 to 10.5 cm. With a one-frame gap, AP<sub>25</sub> falls to 7.6.
- **Semantics gate association.** Removing the semantic check costs 2.3 AP<sub>25</sub>.
- **Adapting the backbone is essential.** Freezing the pretrained backbone reduces AP<sub>15</sub> by 14.3 points on CA-1M; supervising truncated instead of amodal cuboids hurts association and costs 3–4 AP<sub>15</sub>.
- **Speed is adjustable at inference.** Advancing windows by more than one frame raises throughput from 16 to 63 FPS for only 1.1 AP<sub>25</sub>, without retraining.

---

## Limitations

- **Static scenes.** Moving objects can introduce incorrect constraints, and the model has only been trained on indoor environments.
- **Metric depth of object centers** remains the main error source; center errors can hamper association and optimization, especially under domain shift.
- **Large inter-frame motion** challenges the short-window predictor.
- **Category-level semantics.** Embeddings are supervised per category, not per instance, so adjacent objects of the same category (e.g., stacked speakers) can be confused.

{% comment %}
TODO: enable once the arXiv entry exists.

---

## Citation

```bibtex
```
{% endcomment %}
