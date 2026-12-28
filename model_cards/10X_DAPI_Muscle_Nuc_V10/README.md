---
license: mit
library_name: cellpose
pipeline_tag: image-segmentation
tags:
  - cellpose
  - nuclei-segmentation
  - instance-segmentation
  - microscopy
  - fluorescence
  - DAPI
  - skeletal-muscle
  - mouse
---

# Cellpose model: 10X DAPI muscle nuclei (V10)

A custom [Cellpose](https://github.com/MouseLand/cellpose) model for segmenting nuclei in 10X widefield DAPI images of mouse skeletal muscle sections. It was fine-tuned from the built-in Cellpose `nuclei` model by human-in-the-loop training.

- **File:** `10X_DAPI_Muscle_Nuc_V10` (internal name `Nuclei_V10`); a PyTorch state dict in the standard Cellpose format
- **Developed and trained by:** Matthew J. Burke ([ORCID](https://orcid.org/0000-0002-9112-5452)), Department of Molecular Microbiology and Immunology, School of Medicine, University of Missouri, Columbia, MO
- **Paper:** Burke MJ, Yue Y, Han J, et al., manuscript under review
- **Code and pipelines:** https://github.com/mjburke3/Cellpose-3-models and https://github.com/mjburke3/CellProfiler_BaseScopeRED
- **Archived release:** https://doi.org/10.5281/zenodo.25732059 (v1.0)

## Model details

| | |
|---|---|
| Architecture | Cellpose U-Net with style vector (Cellpose 3 network) |
| Base model | Cellpose built-in `nuclei` (`nucleitorch_0`); confirmed by weight comparison (correlation 0.999 with `nuclei`, 0.01 with `cyto3`) |
| Training software | Cellpose 3.0.10 GUI (Python 3.8.19, PyTorch 2.4.0) |
| Training hardware | NVIDIA RTX A2000 8GB Laptop GPU (CUDA) |
| Training rounds | 10 retraining runs (V number = run) on 11 corrected images; a 12th image was used only for testing |
| Mean training-label diameter (`diam_labels`) | 9.2 px (6.3 µm) |
| Reference diameter (`diam_mean`) | 30 |
| Input | 10X widefield DAPI images (RGB TIFF, 1920 × 1440 px); nuclei in the blue channel |
| Channels used in training | `[3, 0]` (blue, no second channel) |
| Pixel size | 0.685 µm/px (Nikon E800, 10X objective; 1.46 px/µm) |
| Trained | September 2024 |

## Intended use

Instance segmentation of nuclei in DAPI-stained mouse skeletal muscle cryosections imaged at 10X on the same or a similar microscope. It is suitable as a starting point for fine-tuning on related images.

**Out of scope without retraining or checking:** other stains, tissues, species, magnifications far from the training scale without setting the diameter, and confocal or high-NA images that look substantially different.

## Training data

- 12 images of DAPI-stained mouse skeletal muscle sections, 24,587 annotated nuclei in total.
- Images were a subset of the experimental dataset.
- Images and corrected masks (Cellpose `_seg.npy` files) are available at https://doi.org/10.5281/zenodo.25729543.

## Training procedure

Human-in-the-loop fine-tuning (Pachitariu & Stringer, 2022):
1. The built-in `nuclei` model segmented the first image.
2. Masks were corrected by hand in the Cellpose GUI: missed nuclei drawn, false objects removed.
3. The model was retrained on all corrected images, then applied to the next image.
4. This repeated for 10 rounds, until segmentation was judged accurate by visual inspection.

Default Cellpose training settings were used.

## Evaluation

Each image was first segmented by the model current at that round, which had not been trained on it. The correction log stored in each `_seg.npy` file (masks added and removed by hand) gives detection agreement with the corrected masks:

- **Model objects** = final masks − added + removed
- **Recall** = (final − added) / final
- **Precision** = (final − added) / model objects

| | Images | Precision | Recall | F1 |
|---|---|---|---|---|
| Intermediate rounds (models V1–V9) | 10 | | | median 0.979 (range 0.954–0.992) |
| **Final model (V10), held-out image** | 1 (1,999 nuclei) | 1.000 | 0.998 | **0.999** |

The held-out image was corrected after V10 was saved and was never used for training: 4 nuclei added by hand and none removed. Reshaped outlines are not counted, so these figures measure detection, not boundary accuracy. Per-image values are in `evaluation/training_correction_log_summary.csv` in this repository.

## How to use

**Python (Cellpose 3.x):**

```python
from cellpose import models, io
model = models.CellposeModel(gpu=True, pretrained_model="10X_DAPI_Muscle_Nuc_V10")
img = io.imread("image.tif")
masks, flows, styles = model.eval(img, channels=[3, 0], diameter=9.2)
```

**CellProfiler (RunCellpose plugin):**
1. Set the detection mode to custom and point to this file.
2. Set the expected diameter to 9.2 px at 10X, scaled for other magnifications (for example 36 px at 40X on the Nikon E800, 0.175 µm/px).

### Settings used in the manuscript

In the muscle pipeline, this model was applied at 40X to the hematoxylin channel unmixed from brightfield BaseScope images (CellProfiler UnmixColors, then ReduceNoise). Settings:
- Cellpose v2 via Docker image `cellprofiler/runcellpose_with_pretrained:2.3.2`
- expected diameter 35 px
- flow threshold 0.7
- cell probability threshold 0.0

Its objects were combined (union) with those of `20X_HE_Muscle_Nuc_V27`. See the pipelines repository.

## Limitations

- Accuracy figures come from a single held-out image of the training domain (10X DAPI). They do not measure performance on the unmixed brightfield images to which the model was applied in the manuscript.
- The model is specific to the training imaging setup. Check segmentation visually, or retrain from this model, before use on new data.

## Acknowledgements

We thank Jonathan Benson and Rae Tordilla for help with manual mask correction during human-in-the-loop training.

## License

MIT License. The model is fine-tuned from a Cellpose model, which is distributed under the BSD 3-Clause license.

## Citation

Burke MJ, Yue Y, Han J, et al. Manuscript under review. This citation will be updated on publication.

Please also cite Cellpose:
- Stringer C, Wang T, Michaelos M, Pachitariu M. Cellpose: a generalist algorithm for cellular segmentation. *Nat Methods* 18, 100–106 (2021). https://doi.org/10.1038/s41592-020-01018-x
- Pachitariu M, Stringer C. Cellpose 2.0: how to train your own model. *Nat Methods* 19, 1634–1641 (2022). https://doi.org/10.1038/s41592-022-01663-4
