---
layout: project
title: Emergence of a Shared Canonical Object Frame from In-the-Wild Videos
short_title: Canonical Object Frame Emergence
description: A shared canonical object frame emerges from self-supervised training on ~160k in-the-wild object videos, without canonical pose labels.
permalink: /projects/canonical-frame/
img: assets/img/canonic/Teaser.png
importance: 1
category: research
authors: "[Tom Fischer](/)<sup>1</sup>, Martin Sundermeyer<sup>2</sup>, Adam Kortylewski<sup>3</sup>, Eddy Ilg<sup>1,†</sup>"
affiliations: "<sup>1</sup>University of Technology Nuremberg, <sup>2</sup>Google, <sup>3</sup>CISPA Helmholtz Center for Information Security<br><sup>†</sup>Now at Google; work done while at the University of Technology Nuremberg."
venue: NeurIPS 2026
links:
  - name: arXiv
    url: https://arxiv.org/abs/2606.30058
  - name: Code
    url: https://github.com/Fischer-Tom/Emergent-Canonical-Frame
  - name: BibTeX
    url: "#citation"
---


{% capture caption %}**Three approaches for learning canonical object frames.** *Top left:* supervised methods obtain a shared canonical frame from aligned CAD models or manual pose annotation, which is expensive to scale. *Bottom left:* self-supervised category-level methods learn from object-centric videos without canonical labels, but train separate models per category and produce no frame shared across categories. *Right:* our approach trains a single model across all categories by routing noisy SfM reconstructions through a shared geometric bottleneck, producing a shared canonical frame without canonical pose labels or category conditioning.{% endcapture %}
{% include project_figure.liquid path="assets/img/canonic/Teaser.png" alt="Three approaches for learning canonical object frames" caption=caption %}

## Abstract

Comparing object orientations and positions across different instances requires their poses to be expressed in a shared canonical frame. Establishing such frames has traditionally required manual annotation, creating a scaling bottleneck that limits category and instance diversity. We show that a shared canonical frame can instead **emerge from self-supervised training on object-centric videos** of rigid objects captured in the wild, using only noisy camera poses from Structure-from-Motion. Our key idea is to route all training sequences through a **shared geometric bottleneck**: a coarse canonical mesh that carries no category-specific detail. By learning dense correspondences from image pixels to this mesh, and estimating per-sequence alignments from noisy SfM geometry, a common canonical frame emerges from multi-view consistency and the semantic priors of the feature extractor, without any canonical pose labels or category conditioning. Trained in a self-supervised manner on ~160,000 in-the-wild object videos, our method achieves competitive accuracy on category-level pose estimation benchmarks compared to methods that rely on canonical pose supervision.

## Method

{% capture caption %}**Method overview.** (a) The shared geometric bottleneck is a canonical mesh in a fixed coordinate frame. (b) Each image is processed independently: the correspondence network predicts dense 2D–3D correspondences from pixels to mesh vertices. (c) During training, a per-sequence rotation aligns each sequence's SfM frame to the canonical mesh frame, turning SfM-derived correspondences into pseudo-labels for the correspondence network. At inference, correspondences are predicted from a single view and the pose is recovered via PnP.{% endcapture %}
{% include project_figure.liquid path="assets/img/canonic/method_overview.png" alt="Method overview" caption=caption %}

The network and the alignments **improve together**: better correspondences give better alignments, which give better pseudo-labels. Because every sequence must map onto the same featureless cube, semantically similar parts of different objects are pushed toward the same regions of the mesh, and a shared frame emerges.

## Results

{% capture caption %}**Qualitative pose predictions** across diverse categories and benchmarks, visualized as canonical axes. A single fixed rotation is applied to all predictions for visualization, with no per-category or per-dataset adjustment. "Front" and "up" are never supervised, yet they consistently land on the same axes. Also shown are limitations: the laptop is articulated, so its frame follows the dominant part; left and right shoes share one frame, since chirality is not modeled.{% endcapture %}
{% include project_figure.liquid path="assets/img/canonic/QualitativeMain.png" alt="Qualitative pose predictions" caption=caption %}

We train **once** on UCO3D (~160k real object-centric videos) and evaluate on five benchmarks (REAL275, Omni6DPose, Objectron, Pascal3D+ and ImageNet3D) without dataset-specific fine-tuning. The table shows the average median rotation error (°) and Acc@30° (%).

<div class="table-scroll" markdown="1">

| Model | Canonical labels | Training data | Median error ↓ | Acc@30° ↑ |
| --- | :---: | :---: | ---: | ---: |
| QWEN3-VL | ✓ | R.+S. | 57.2 | 27.7 |
| OriAny.V1 | ✓ | S. | 31.5 | 54.1 |
| OriAny.V1† | ✓ | R.+S. | 27.5 | 57.5 |
| OriAny.V2† | ✓ | R.+S. | <u>26.9</u> | <u>58.6</u> |
| **Ours** | ✗ | R. | **25.5** | **61.8** |

</div>

† Trained on ImageNet3D, which overlaps with Pascal3D+. R.: real, S.: synthetic.
{: .note }

Despite using **no canonical pose labels** and only real video, our method achieves the **best average** across all five datasets.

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
