---
license: mit
library_name: cellpose
pipeline_tag: image-segmentation
tags:
  - cellpose
  - nuclei-segmentation
  - instance-segmentation
  - histology
  - brightfield
  - hematoxylin
  - color-deconvolution
  - liver
  - mouse
---

# Cellpose model: 40X liver nuclei, unmixed hematoxylin (v20)

A custom [Cellpose](https://github.com/MouseLand/cellpose) model for segmenting nuclei in the hematoxylin channel unmixed (color-deconvolved) from 40X brightfield images of liver sections. It was fine-tuned from the Cellpose3 `cyto3` model by human-in-the-loop training.

- **File:** `40X_Liver_Nuclei_UnmixColors_V20` (internal name `liver_gil1hematox_v20`); a PyTorch state dict in the standard Cellpose format
- **Developed and trained by:** Matthew J. Burke ([ORCID](https://orcid.org/0000-0002-9112-5452)), Department of Molecular Microbiology and Immunology, School of Medicine, University of Missouri, Columbia, MO
- **Paper:** Burke MJ, Yue Y, Han J, et al., manuscript under review
- **Code and pipelines:** https://github.com/mjburke3/Cellpose-3-models and https://github.com/mjburke3/CellProfiler_BaseScopeRED
- **Archived release:** https://doi.org/10.5281/zenodo.25732059 (v1.0)

## Model details

| | |
|---|---|
| Architecture | Cellpose U-Net with style vector (Cellpose 3 network) |
| Base model | Cellpose3 `cyto3`; confirmed by weight comparison (correlation 1.000 with `cyto3`, 0.01 with `nuclei`). All saved versions v1–v20 descend from `cyto3`. |
| Training software | Cellpose 3.0.10 GUI (Python 3.8.19, PyTorch 2.4.0) |
| Training hardware | NVIDIA RTX A2000 8GB Laptop GPU (CUDA) |
| Training rounds | 20 retraining runs (v number = run) on 21 corrected images; a 22nd image was used only for testing |
| Mean training-label diameter (`diam_labels`) | 50.0 px (8.7 µm) |
| Reference diameter (`diam_mean`) | 30 |
| Input | Greyscale hematoxylin channel produced by CellProfiler UnmixColors (preset "Hematoxylin and PAS") from 40X RGB brightfield images of BaseScope/RNAscope RED-stained mouse liver sections |
| Pixel size | 0.175 µm/px (Nikon E800, 40X objective; 5.72 px/µm) |
| Trained | May 2026 |

## Intended use

Instance segmentation of nuclei in hematoxylin-counterstained mouse liver sections at 40X, after color deconvolution to a hematoxylin channel. It was developed to count nuclei and assign ISH (RED chromogen) signal to them.

**Out of scope without retraining or checking:** raw RGB images without unmixing, other tissues or stains, other magnifications without setting the diameter, and other color-deconvolution settings.

## Training data

- 22 unmixed hematoxylin images of mouse liver sections, 6,872 annotated nuclei in total.
- Images were a subset of the experimental dataset.
- Images and corrected masks (Cellpose `_seg.npy` files) are available at https://doi.org/10.5281/zenodo.25729543.

## Training procedure

Human-in-the-loop fine-tuning (Pachitariu & Stringer, 2022):
1. Initial masks for the first image came from the built-in Cellpose `nuclei` model.
2. The model was then fine-tuned from `cyto3`.
3. For each further image, the current model segmented it, masks were corrected by hand in the Cellpose GUI, and the model was retrained on all corrected images.
4. This repeated for 20 rounds, until segmentation was judged accurate by visual inspection.

Default Cellpose training settings were used.

## Evaluation

Each image was first segmented by the model current at that round, which had not been trained on it. The correction log stored in each `_seg.npy` file (masks added and removed by hand) gives detection agreement with the corrected masks:

- **Model objects** = final masks − added + removed
- **Recall** = (final − added) / final
- **Precision** = (final − added) / model objects

| | Images | Precision | Recall | F1 |
|---|---|---|---|---|
| Built-in `nuclei` model, before training | 1 | 0.916 | 0.878 | 0.897 |
| Intermediate rounds (v1–v19) | 20 | | | median 0.983 (range 0.863–0.994) |
| **Final model (v20), held-out image** | 1 (342 nuclei) | 1.000 | 0.997 | **0.999** |

The held-out image was corrected after v20 was saved and was never used for training: 1 nucleus added by hand and none removed. The lowest intermediate value (F1 0.863, round 12) reflects one difficult image, not a model change. Reshaped outlines are not counted, so these figures measure detection, not boundary accuracy. Per-image values are in `evaluation/training_correction_log_summary.csv` in this repository.

## How to use

**Python (Cellpose 3.x):** the input is the single-channel unmixed hematoxylin image, with nuclei bright.

```python
from cellpose import models, io
model = models.CellposeModel(gpu=True, pretrained_model="40X_Liver_Nuclei_UnmixColors_V20")
img = io.imread("image_hematox.tiff")
masks, flows, styles = model.eval(img, channels=[0, 0], diameter=50)
```

**CellProfiler (RunCellpose plugin):** run UnmixColors (hematoxylin), then the custom model with an expected diameter of 50 px.

### Settings used in the manuscript

Liver pipeline: UnmixColors (hematoxylin), median filter and ReduceNoise, then RunCellpose with:
- Cellpose v2 via Docker image `cellprofiler/runcellpose_with_pretrained:2.3.2`
- expected diameter 50 px
- flow threshold 0.4
- cell probability threshold 0.0
- minimum size 15 px

See the pipelines repository.

## Limitations

- Accuracy figures come from a single held-out image plus round-by-round correction logs, all from one laboratory and imaging setup.
- Performance depends on the color-deconvolution settings. Check segmentation visually, or retrain from this model, before use on new data.

## Acknowledgements

We thank Jonathan Benson and Rae Tordilla for help with manual mask correction during human-in-the-loop training.

## License

MIT License. The model is fine-tuned from a Cellpose model, which is distributed under the BSD 3-Clause license.

## Citation

Burke MJ, Yue Y, Han J, et al. Manuscript under review. This citation will be updated on publication.

Please also cite Cellpose:
- Stringer C, Pachitariu M. Cellpose3: one-click image restoration for improved cellular segmentation. *Nat Methods* (2025). https://doi.org/10.1038/s41592-025-02595-5
- Pachitariu M, Stringer C. Cellpose 2.0: how to train your own model. *Nat Methods* 19, 1634–1641 (2022). https://doi.org/10.1038/s41592-022-01663-4
