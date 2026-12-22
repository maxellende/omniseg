<div align="center">

# OmniSeg: Local Attention Learns From Registration For In-Context Medical Image Segmentation

### ICLR 2027

Arthur Ndoko<sup>1,2*</sup>, Maxellende Julienne<sup>2*</sup>, Clément Rambour<sup>2</sup>, Mathieu De Craene<sup>1</sup>, <a href="https://thome.isir.upmc.fr/">Nicolas Thome</a><sup>2,3,4</sup>

<sup>1</sup>Dassault Systèmes, France &nbsp;&middot;&nbsp; <sup>2</sup>Sorbonne Université, CNRS, ISIR, F-75005 Paris, France &nbsp;&middot;&nbsp; <sup>3</sup>LLS, CNRS, Montreal, QC H2S 3H1 &nbsp;&middot;&nbsp; <sup>4</sup>Institut Universitaire de France (IUF)

<sup>*</sup>Equal contribution

[![Project Page](https://img.shields.io/badge/Project-Page-blue.svg)](https://maxellende.github.io/omniseg-universal-med-seg/) [![arXiv](https://img.shields.io/badge/arXiv-2612.32294-b31b1b.svg)](https://arxiv.org/abs/2612.32294) ![Weights](https://img.shields.io/badge/Weights-coming%20soon-lightgrey.svg) ![3D Slicer](https://img.shields.io/badge/3D%20Slicer%20plugin-coming%20soon-lightgrey.svg)

</div>

---

<div align="center">

## Unlocking universal medical segmentation with in-context learning robust to spatial misalignment

<img src="https://raw.githubusercontent.com/maxellende/omniseg-universal-med-seg/main/assets/CT_AMOS_seed58.png" width="100%" alt="Gradual registration of a context mask onto the query mask across the SpotBlocks, from L=4 to L=0, for a liver CT example from AMOS. The Dice between the warped context mask and the query mask rises from 0.76 to 0.96.">

*Gradual registration of context onto query for the liver (AMOS), from the bottleneck (L=4) to the last decoder level (L=0).
Top row shows the DVFs computed from feature maps in the SRM, with the context-query mask overlay.
Middle row overlaps the warped context mask on the query mask.
Bottom row shows the deformation grid.*

</div>

---

Official implementation of **Local Attention Learns From Registration For In-Context Medical Image Segmentation** (*ICLR 2027*).

> **TL;DR — In-context segmentation that aligns the context onto the query.**
> In-Context Segmentation (ICS) uses a small set of annotated samples as a prompt and has proven to be a powerful paradigm for both domain and task generalization in medical image segmentation. However, current ICS models often assume that the query image and the provided context are spatially aligned, a condition frequently unmet in real-world clinical scenarios.
>
> **OmniSeg** dynamically aligns context and query representations. It outperforms state-of-the-art ICS methods by an average of **9.8 Dice points** over the best baseline across **10 held-out datasets**.

## News & Updates

- [ ] Release the code and pretrained weights.
- [ ] Release the 3D Slicer plugin.
- [x] Paper available on [arXiv](https://arxiv.org/abs/2612.32294).
- [x] OmniSeg is accepted at ICLR 2027.

---

## Method

OmniSeg has two core contributions:

- **SpotBlock**: a new module combining spatial and contextual dense attention.
- **Deep registration scheme**: supervises this attention with a registration loss.

Our method better leverages the context set, which is crucial for out-of-distribution scenarios, and thus achieves strong generalization.
Our approach paves the way for a new generation of spatially aware ICS models.

<div align="center">

<img src="https://raw.githubusercontent.com/maxellende/omniseg-universal-med-seg/main/assets/overview.png" width="100%" alt="OmniSeg architecture: two-branch encoder, SpotBlocks in the bottleneck and decoder, a segmentation loss on the output, and a registration loss at every decoder level.">

*OmniSeg is a U-shaped network. A two-branch convolutional encoder processes the query and the context separately, then the bottleneck and decoder fuse them with a succession of **SpotBlocks**.*

</div>

---

## Installation

OmniSeg uses [uv](https://docs.astral.sh/uv/) to manage its Python environment.

```sh
git clone https://github.com/maxellende/omniseg.git
cd omniseg
uv sync                      # TODO: creates .venv and installs dependencies
source .venv/bin/activate
```

---

## Training

```sh
# TODO: training command
```

---

## Inference

```sh
# TODO: download the pretrained weights
# TODO: inference command
```

---

## Results

We assembled **1.8 million image-mask pairs** across **8 imaging modalities** and 80 subsets.
Models are evaluated on **10 held-out datasets**, including PET, a modality never seen by OmniSeg during training.

| Model | IBD (MRI) | ACDC (MRI) | TS Muscles (CT) | AMOS (CT) | autoPET (PET) | BUID (US) | HipXRay (X-ray) | PanDental (X-ray) | SCR (X-ray) | WBC (Micro.) | All tasks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| INSID3 | 3.2 | 2.9 | 1.9 | 2.4 | 0.0 | 13.9 | 38.9 | 46.6 | 17.1 | 25.1 | 3.9 |
| SegGPT | 35.3 | 51.8 | 31.1 | 36.2 | 2.4 | 34.5 | 94.3 | 93.4 | 81.6 | 84.3 | 37.1 |
| Tyche-TS | 47.3 | 68.7 | 54.1 | 50.4 | 19.1 | 60.7 | 93.1 | 93.4 | 84.3 | 89.0 | 54.1 |
| UniverSeg | 53.8 | 71.6 | 59.9 | 58.3 | 9.2 | 58.7 | 91.6 | 93.2 | 84.4 | 87.0 | 59.7 |
| MultiverSeg | 58.6 | 76.8 | 71.1 | 66.6 | 17.5 | 64.8 | 96.4 | 94.4 | 89.3 | **90.5** | 68.1 |
| UniMedSeg | 43.7 | 64.1 | 54.9 | 56.8 | 18.9 | 44.7 | 82.5 | 82.2 | 73.3 | 85.8 | 54.5 |
| **OmniSeg** | **63.1** | **83.1** | **83.0** | **79.3** | **28.9** | **67.4** | **97.0** | **94.9** | **91.8** | 90.3 | **77.9** |

Dice score (higher is better) with 16 context examples. Baselines use their released pretrained weights. Best in bold. SegGPT performance on TS Muscles is computed on 10,000 samples. The strongest baseline, MultiverSeg, still underperforms OmniSeg by 5.9 Dice points when retrained with the same data and recipe as ours.

<div align="center">

<img src="https://raw.githubusercontent.com/maxellende/omniseg-universal-med-seg/main/assets/qualitative.png" width="100%" alt="Grid comparing ground truth, UniverSeg, MultiverSeg and OmniSeg masks on ten held-out datasets.">

*Predictions of OmniSeg and baselines on one example from each held-out dataset, with 16 context examples. The Dice score is shown in the corner of each prediction.*

</div>

---

## Citation

If you find our work useful, please cite our paper:

```bibtex
@misc{ndoko2026localattentionlearnsregistration,
      title={Local Attention Learns From Registration For In-Context Medical Image Segmentation},
      author={Arthur Ndoko and Maxellende Julienne and Clément Rambour and Mathieu De Craene and Nicolas Thome},
      year={2026},
      eprint={2612.32294},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2612.32294},
}
```
