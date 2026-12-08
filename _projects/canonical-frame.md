---
layout: page
title: Emergence of a Shared Canonical Object Frame from In-the-Wild Videos
short_title: Canonical Object Frame Emergence
description: A shared canonical object frame emerges from self-supervised training on ~160k in-the-wild object videos, without canonical pose labels.
permalink: /projects/canonical-frame/
img: assets/img/canonic/Teaser.png
importance: 1
category: research
---

**Tom Fischer**<sup>1</sup>, Martin Sundermeyer<sup>2</sup>, Adam Kortylewski<sup>3</sup>, Eddy Ilg<sup>1,†</sup>

<sup>1</sup>University of Technology Nuremberg · <sup>2</sup>Google · <sup>3</sup>CISPA Helmholtz Center for Information Security  
<sup>†</sup>Now at Google; work done while at the University of Technology Nuremberg.

*NeurIPS 2026*

[💻 Code & Checkpoint](https://github.com/Fischer-Tom/Emergent-Canonical-Frame){: .btn .btn-primary }
[📝 BibTeX](#citation){: .btn }

{% include figure.liquid path="assets/img/canonic/Teaser.png" title="Three approaches for learning canonical object frames." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Three approaches for learning canonical object frames.** *Top left:* supervised methods obtain a shared canonical frame from aligned CAD models or manual pose annotation, which is expensive to scale. *Bottom left:* self-supervised category-level methods learn from object-centric videos without canonical labels, but train separate models per category and produce no frame shared across categories. *Right:* our approach trains a single model across all categories by routing noisy SfM reconstructions through a shared geometric bottleneck, producing a shared canonical frame without canonical pose labels or category conditioning.
</div>

---

## TL;DR

Train one network on ~160k casually captured object videos, using only noisy Structure-from-Motion camera poses. Force every video through the same coarse cube. A canonical object frame — where "front" and "up" mean the same thing for a car, a chair, and a teddy bear — emerges on its own. At test time, a single RGB image is enough to recover the object's 3D rotation in that shared frame.

---

## Abstract

Comparing object orientations and positions across different instances requires their poses to be expressed in a shared canonical frame. Establishing such frames has traditionally required manual annotation, creating a scaling bottleneck that limits category and instance diversity. We show that a shared canonical frame can instead **emerge from self-supervised training on object-centric videos** of rigid objects captured in the wild, using only noisy camera poses from Structure-from-Motion. Our key idea is to route all training sequences through a **shared geometric bottleneck**: a coarse canonical mesh that carries no category-specific detail. By learning dense correspondences from image pixels to this mesh, and estimating per-sequence alignments from noisy SfM geometry, a common canonical frame emerges from multi-view consistency and the semantic priors of the feature extractor, without any canonical pose labels or category conditioning. Trained in a self-supervised manner on ~160,000 in-the-wild object videos, our method achieves competitive accuracy on category-level pose estimation benchmarks compared to methods that rely on canonical pose supervision.

---

## Why Is This Hard?

Object-centric videos of rigid objects are abundant, and SfM recovers camera poses and coarse geometry from them without any annotation. But every SfM reconstruction lives in its **own arbitrary coordinate system**. Two videos of two different cars each yield internally consistent poses, yet their coordinate frames bear no relation to each other, let alone to a shared notion of "front", "up", or "left".

Geometric registration such as ICP can align sufficiently similar shapes, but it cannot establish semantic axes across objects with different geometry or topology. Learning a shared frame therefore needs a signal that transfers *semantic* orientation across sequences — something per-sequence geometry alone does not provide.

---

## Method

{% include figure.liquid path="assets/img/canonic/method_overview.png" title="Method overview." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Method overview.** (a) The shared geometric bottleneck is a canonical mesh in a fixed coordinate frame. (b) Each image is processed independently: the correspondence network predicts dense 2D–3D correspondences from pixels to mesh vertices. (c) During training, a per-sequence rotation aligns each sequence's SfM frame to the canonical mesh frame, turning SfM-derived correspondences into pseudo-labels for the correspondence network. At inference, correspondences are predicted from a single view and the pose is recovered via PnP.
</div>

The method has three components:

1. **Canonical mesh (the bottleneck).** A unit cube with ~1,000 surface vertices defines a fixed canonical frame. It is a coordinate scaffold, not a model of the object: it carries no category- or instance-specific detail, so the network must rely on *appearance* rather than shape matching. The cube's faces, edges, and corners provide discrete orientation anchors, while its equal side lengths leave the three axes interchangeable — semantic axes must come from visual evidence, not from the object's aspect ratio.

2. **Correspondence prediction.** A DINOv3 backbone (fine-tuned with LoRA) extracts dense features, and a transformer decoder turns learnable per-vertex embeddings into vertex descriptors. Correspondence is framed as **classification over mesh vertices**: each pixel gets a softmax distribution over vertices, and its expected canonical 3D coordinate follows from that distribution. A separate head predicts the object mask.

3. **Per-sequence alignment.** Each sequence's SfM frame is initialized with PCA on the masked point cloud, then refined during training by solving Wahba's problem (closed-form SVD inside RANSAC) between the network's predicted canonical coordinates and the coordinates rendered under the SfM poses. Pixels are weighted by the confidence (inverse entropy) of the predicted distribution. The aligned poses are then used to rasterize the cube and produce the pseudo-labels for a cross-entropy loss.

The network and the alignments **improve together**: better correspondences give better alignments, which give better pseudo-labels. Because every sequence must map onto the same featureless cube, semantically similar parts of different objects are pushed toward the same regions of the mesh, and a shared frame emerges.

**Inference** needs no alignment, no PCA, and no category label: a single forward pass predicts correspondences and a mask, and EPnP with RANSAC recovers the 3D rotation and scale-normalized translation in the canonical frame.

### From PCA initialization to a semantic frame

{% include figure.liquid path="assets/img/canonic/alignment_qual.png" title="From PCA initialization to learned alignment." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**From PCA initialization to learned alignment.** Four UCO3D training sequences (helicopter, cap, truck, mouse), three frames each. Columns per sequence: input frame, coordinate map under the PCA initialization, correspondences predicted by the trained network, and coordinate map under the learned per-sequence alignment (the final pseudo-label). Colors encode canonical 3D coordinates.
</div>

PCA assigns axes by geometric extent, which captures coarse structure but cannot tell front from back. Under PCA, the red corner of the cube marks a different part of each object — front-right-bottom for the helicopter and mouse, back-left-bottom for the cap and the truck. After learned alignment it marks the **back-right-top of all four objects**: the alignment resolves the front/back and left/right ambiguities that PCA leaves open and places objects from four different categories into one semantic frame.

---

## Qualitative Results

{% include figure.liquid path="assets/img/canonic/QualitativeMain.png" title="Qualitative pose predictions." class="img-fluid rounded z-depth-1" width="100%" %}

<div class="caption" markdown="1">
**Qualitative pose predictions** across diverse categories and benchmarks, visualized as canonical axes. A single fixed rotation is applied to all predictions for visualization, with no per-category or per-dataset adjustment. "Front" and "up" are never supervised, yet they consistently land on the same axes. Also shown are limitations: the laptop is articulated, so its frame follows the dominant part; left and right shoes share one frame, since chirality is not modeled.
</div>

---

## Results

### Transfer across benchmarks

We train **once** on UCO3D (~160k real object-centric videos) and evaluate on five benchmarks without dataset-specific fine-tuning, reporting median geodesic rotation error (°) and Acc@30° (%) with symmetry-aware evaluation. *Can.* indicates whether canonical pose labels are used in training; *Train* indicates real (R.) or synthetic (S.) training data.

<div class="table-responsive" markdown="1">

| Model | Can. | Train | REAL275 Med ↓ | REAL275 Acc30 ↑ | Omni6DPose Med ↓ | Omni6DPose Acc30 ↑ | Objectron Med ↓ | Objectron Acc30 ↑ | Pascal3D+ Med ↓ | Pascal3D+ Acc30 ↑ | ImageNet3D Med ↓ | ImageNet3D Acc30 ↑ | Avg. Med ↓ | Avg. Acc30 ↑ |
|---|:---:|:---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| QWEN3-VL | ✓ | R.+S. | 38.7 | 37.6 | 70.6 | 18.8 | 49.0 | 31.1 | 61.1 | 27.0 | 66.5 | 24.0 | 57.2 | 27.7 |
| OriAny.V1 | ✓ | S. | 28.4 | 52.2 | 62.8 | <u>36.7</u> | 18.4 | 60.4 | 18.1 | 71.0 | 29.7 | 50.3 | 31.5 | 54.1 |
| OriAny.V1† | ✓ | R.+S. | 26.7 | 54.1 | 54.5 | 31.5 | **15.1** | <u>67.7</u> | <span style="color:lightgray">**15.7**</span> | <span style="color:lightgray"><u>78.4</u></span> | <span style="color:lightgray"><u>25.7</u></span> | <span style="color:lightgray">**55.6**</span> | 27.5 | 57.5 |
| OriAny.V2† | ✓ | R.+S. | **21.3** | <u>57.0</u> | **47.7** | **39.2** | 19.8 | 66.2 | <span style="color:lightgray"><u>17.5</u></span> | <span style="color:lightgray">76.5</span> | <span style="color:lightgray">28.1</span> | <span style="color:lightgray">54.1</span> | <u>26.9</u> | <u>58.6</u> |
| **Ours** | ✗ | R. | <u>21.8</u> | **70.0** | <u>49.2</u> | 35.2 | <u>15.3</u> | **69.2** | **15.7** | **79.8** | **25.5** | <u>55.0</u> | **25.5** | **61.8** |

</div>

† Trained on ImageNet3D, which overlaps with Pascal3D+; gray metrics mark settings where these methods have an advantage.

Despite using **no canonical pose labels** and only real video, our method achieves the **best average** across all five datasets. The strongest results are on Objectron and Pascal3D+, where most categories have distinctive semantic axes. On Omni6DPose we trail OrientAnything V2, which we attribute to the dataset's large share of symmetric objects (see [Analysis](#analysis)).

### Scale beats per-category training

Compared to self-supervised methods that train a separate model per category (Acc@30°, %):

<div class="table-responsive" markdown="1">

| Setting | Method | Training videos | Pascal3D+ | ObjectNet3D | Mean |
|---|---|---|---:|---:|---:|
| category-specific | ZSP | 50 seq. / cat. | 46.0 | 42.2 | 44.1 |
| category-specific | UOP3D | 50 seq. / cat. | 69.2 | 52.4 | 60.8 |
| category-specific | Common3D | 50 seq. / cat. | 75.3 | 56.8 | 66.1 |
| category-agnostic | Ours (same cats., 50 seq. / cat.) | 50 seq. / cat. | 68.1 | 53.6 | 60.9 |
| category-agnostic | Ours (same cats., all seq.) | all seq. / cat. | <u>81.6</u> | <u>63.1</u> | <u>72.4</u> |
| category-agnostic | **Ours** | ~160k seq. | **85.9** | **70.0** | **77.9** |

</div>

With the same data budget, our model is competitive with category-specific methods. Scaling within the target categories helps substantially, and training category-agnostically on all of UCO3D helps most — cross-category training transfers useful structure even to the categories seen during training.

### Ablations

Each row changes one design choice from the full model (first row). *K* is the number of training views per sequence.

<div class="table-responsive" markdown="1">

| Mesh | PCA | Align. | K | Objectron Med ↓ | Objectron Acc30 ↑ | Pascal3D+ Med ↓ | Pascal3D+ Acc30 ↑ | ImageNet3D Med ↓ | ImageNet3D Acc30 ↑ |
|---|:---:|:---:|:---:|---:|---:|---:|---:|---:|---:|
| **Cube** | ✓ | ✓ | 4 | **15.3** | **69.2** | **15.7** | **79.8** | **25.5** | **55.0** |
| Cube | ✗ | ✓ | 4 | 17.7 | 65.1 | 17.5 | 76.6 | 27.5 | 53.1 |
| Cube | ✓ | ✗ | 4 | 32.0 | 49.1 | 25.0 | 55.0 | 33.6 | 45.0 |
| Rect. prism | ✓ | ✓ | 4 | 17.0 | 66.8 | 15.4 | 79.5 | 28.5 | 52.0 |
| Sphere | ✓ | ✓ | 4 | 19.6 | 63.3 | 17.6 | 75.5 | 27.1 | 53.8 |
| Cylinder | ✓ | ✓ | 4 | 20.9 | 62.9 | 18.4 | 74.1 | 29.4 | 50.1 |
| Cube | ✓ | ✓ | 2 | 18.2 | 64.4 | 19.6 | 72.5 | 27.0 | 53.9 |
| Cube | ✓ | ✓ | 1 | 57.3 | 32.5 | 53.0 | 28.0 | 50.9 | 33.9 |

</div>

- **PCA and learned alignment are complementary.** PCA captures geometric structure (elongation, flatness), which is often enough for symmetric objects. The learned alignment adds the semantic disambiguation — front vs. back — giving large gains where categories have distinctive semantic axes (Pascal3D+ 55.0% → 79.8%, Objectron 49.1% → 69.2%).
- **Mesh shape matters, but the bottleneck principle is robust.** The primitive needs enough structure to anchor orientation while staying neutral about which axis gets which meaning. The cube is the only tested shape that does both: a rectangular prism imposes a long/medium/short axis convention that doesn't transfer across categories, and a sphere offers no orientation anchors. All primitives still work reasonably well.
- **Multi-view coverage matters.** Going from four to two views per sequence costs a few points; a single view makes the alignment underconstrained and collapses performance.

---

## Analysis

### Is the frame really shared?

{% include figure.liquid path="assets/img/canonic/convention_clusters.png" title="Convention mappings cluster across categories." class="img-fluid rounded z-depth-1 mx-auto d-block" width="70%" %}

<div class="caption" markdown="1">
**Convention mappings cluster across categories.** For each non-symmetric ImageNet3D category, we estimate the rotation that maps our frame to the dataset's convention and plot where it sends a fixed reference direction on the unit sphere. 88 of 129 categories fall into one dominant mode.
</div>

Our canonical frame can differ from a dataset's annotation convention by a fixed rotation, so for evaluation we estimate one mapping per category on held-out training data. If the learned frame is shared, these mappings should agree — and they do: **88 of 129** non-symmetric categories collapse onto a single mode (aeroplane, car, chair, …). The remaining small modes are mostly geometrically ambiguous objects (calculator, padlock, watch, …) where several axis assignments are plausible.

The mapping also does not hide per-category errors: restricting it to the 24 discrete axis permutations of the cube changes Acc@30° by at most 0.1 points. It only selects among axis conventions.

### Unseen categories

On the **32 ImageNet3D categories** with no exact or synonymous match in UCO3D's 1,067-category vocabulary (e.g., jinrikisha, ferris wheel, hovercraft), we reach **52.0% Acc@30°**, compared to 55.5% on the remaining categories — with a near-identical symmetry mix. The model generalizes beyond its training vocabulary.

### Symmetry

The emerged frame is most consistent for objects with distinctive semantic axes. For symmetric objects, the frame is only defined up to the symmetry group. Training does not model symmetry: the alignment commits to one valid option, and the resulting pseudo-labels are geometrically correct but not predictable from appearance. Methods supervised with canonical poses do not face this problem. Consequently, we fall behind on continuously symmetric categories but are consistently stronger on non-symmetric ones (ImageNet3D: 53.6% vs. 46.4% for OrientAnything V2 on non-symmetric categories).

### Occlusion

UCO3D contains little natural occlusion, so we train with random patch occlusion. On OccludedPASCAL3D+ we are strongest at low and moderate occlusion (79.5% Acc@30° at 20–40% occlusion). In a controlled sweep, accuracy degrades gracefully up to ~40% coverage and drops sharply once more than half of the object is hidden.

---

## Limitations

- **Rigid objects only.** For articulated objects (e.g., laptops at different hinge angles), the frame follows whichever part dominates the correspondences.
- **No chirality.** Mirrored instances such as left and right shoes share one canonical frame.
- **Translation up to scale.** Metric scale is ambiguous from a single RGB image.
- **Symmetry is handled only at evaluation.** Jointly learning the canonical frame *and* the symmetry group without labels remains the main open problem.

---

## Citation

```bibtex
@article{fischer2026emergence,
  title={Emergence of a Shared Canonical Object Frame from In-the-Wild Videos},
  author={Fischer, Tom and Sundermeyer, Martin and Kortylewski, Adam and Ilg, Eddy},
  journal={arXiv preprint arXiv:2606.30058},
  year={2026}
}
```

## Acknowledgments

AK acknowledges support via his Emmy Noether Research Group funded by the German Research Foundation (DFG) under grant number 468670075. TF gratefully acknowledges the scientific support and HPC resources provided by the Erlangen National High Performance Computing Center (NHR@FAU) of the Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU) under the BayernKI project v114be. BayernKI funding is provided by Bavarian state authorities.
