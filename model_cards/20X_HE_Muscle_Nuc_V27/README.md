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
  - H&E
  - skeletal-muscle
  - canine
  - mouse
---

# Cellpose model: 20X H&E muscle nuclei (V27)

A custom [Cellpose](https://github.com/MouseLand/cellpose) model for segmenting nuclei in greyscale 20X brightfield images of H&E-stained canine skeletal muscle sections. It was fine-tuned from the built-in Cellpose `nuclei` model by human-in-the-loop training.

- **File:** `20X_HE_Muscle_Nuc_V27` (internal name `20X_HE_CP3_nuc_v27`); a PyTorch state dict in the standard Cellpose format
- **Developed and trained by:** Matthew J. Burke ([ORCID](https://orcid.org/0000-0002-9112-5452)), Department of Molecular Microbiology and Immunology, School of Medicine, University of Missouri, Columbia, MO
- **Paper:** Burke MJ, Yue Y, Han J, et al., manuscript under review
- **Code and pipelines:** https://github.com/mjburke3/Cellpose-3-models and https://github.com/mjburke3/CellProfiler_BaseScopeRED
- **Archived release:** https://doi.org/10.5281/zenodo.25732059 (v1.0)

## Model details

| | |
|---|---|
| Architecture | Cellpose U-Net with style vector (Cellpose 3 network) |
| Base model | Cellpose built-in `nuclei` (`nucleitorch_0`); confirmed by weight comparison (correlation 0.997 with `nuclei`, 0.01 with `cyto3`) |
| Training software | Cellpose 3.0.10 GUI (Python 3.8.19, PyTorch 2.4.0) |
| Training hardware | NVIDIA RTX A2000 8GB Laptop GPU (CUDA) |
| Training rounds | 27 (V number = round) |
| Mean training-label diameter (`diam_labels`) | 12.3 px (4.3 µm) |
| Reference diameter (`diam_mean`) | 17 |
| Input | Greyscale conversion of 20X RGB brightfield images of H&E-stained canine (dog) skeletal muscle sections |
| Pixel size | 0.351 µm/px (Nikon E800, 20X objective; 2.85 px/µm) |
| Model file date | June 2025 |

## Intended use

Instance segmentation of nuclei in H&E-stained skeletal muscle sections at 20X brightfield, used as a greyscale image.

**Out of scope without retraining or checking:** other stains or tissues, species other than dog without checking (it was applied to mouse muscle in the manuscript), and other magnifications without setting the diameter.

## Training data

20X brightfield images of H&E-stained canine skeletal muscle sections, taken on the same Nikon E800 setup (0.351 µm/px). The canine images are confidential data reserved for a separate study, so this training set is not deposited.

## Training procedure

Human-in-the-loop fine-tuning (Pachitariu & Stringer, 2022), starting from the built-in `nuclei` model:
1. The current model segmented a new image.
2. Masks were corrected by hand in the Cellpose GUI.
3. The model was retrained on all corrected images.
4. This repeated for 27 rounds, until segmentation was judged accurate by visual inspection.

Default Cellpose training settings were used.

## Evaluation

Because this model's training set is not public, it was scored separately on two image sets. The final model segmented each image in the Cellpose GUI (3.0.10, greyscale, `channels=[0, 0]`); the masks were then corrected by hand, and the correction log in each `_seg.npy` file gives detection agreement with the corrected masks:

- **Model objects** = final masks − added + removed
- **Recall** = (final − added) / final
- **Precision** = (final − added) / model objects

1. **Held-out canine H&E, 20X** (expected diameter 12.28 px): five images of different canine muscles (temporalis, extensor carpi ulnaris, deltoideus, rectus abdominis, gracilis) that were not used for training.
2. **Manuscript images, 40X** (expected diameter 36.8 px): seven images from the manuscript dataset, mouse and human-xenograft muscle sections with a Gill's #1 hematoxylin counterstain and no eosin, the stain the model was not trained on.

| Image set | Images | Nuclei (corrected) | Added (missed) | Removed (false) | Precision | Recall | F1 (pooled) | F1 per image, median (range) |
|---|---|---|---|---|---|---|---|---|
| Canine H&E 20X, held out | 5 | 1,848 | 20 | 2 | 0.999 | 0.989 | 0.994 | 0.995 (0.990–1.000) |
| Mouse/xenograft hematoxylin 40X, manuscript | 7 | 1,106 | 50 | 4 | 0.996 | 0.955 | 0.975 | 0.974 (0.963–1.000) |

The evaluation images and corrected masks are available at https://doi.org/10.5281/zenodo.25730676. Pooled values sum the counts over all images of a set; per-image values are in `evaluation/he_model_evaluation.csv` in this repository. Errors are almost all missed nuclei: the model rarely draws a false nucleus, but on hematoxylin-only sections it misses about 1 in 22. In the manuscript pipeline its objects are therefore combined (union) with those of `10X_DAPI_Muscle_Nuc_V10` and filtered by size and hematoxylin intensity in CellProfiler. The scores come from the Cellpose GUI, not from the pipeline (which runs Cellpose 2.3.2 at an expected diameter of 35 px and adds that filtering), and from one annotator correcting the model's own output, which tends to favour the model.

Reshaped outlines are not counted, so these figures measure detection, not boundary accuracy.

## How to use

**Python (Cellpose 3.x):**

```python
from cellpose import models, io
model = models.CellposeModel(gpu=True, pretrained_model="20X_HE_Muscle_Nuc_V27")
img = io.imread("image.tif")
masks, flows, styles = model.eval(img, channels=[0, 0], diameter=12.3)
```

**CellProfiler (RunCellpose plugin):** convert the image to greyscale (ColorToGray), then run the custom model with an expected diameter of 12.3 px at 20X, scaled for other magnifications (25 px at 40X on the Nikon E800, 0.175 µm/px).

### Settings used in the manuscript

In the muscle pipeline, this model was applied to the greyscale image of 40X brightfield BaseScope-stained mouse muscle sections (hematoxylin counterstain, no eosin). Settings:
- Cellpose v2 via Docker image `cellprofiler/runcellpose_with_pretrained:2.3.2`
- expected diameter 35 px
- flow threshold 0.7
- cell probability threshold 0.0

Its objects were kept only if their mean intensity in the unmixed hematoxylin channel was above 0.2, then combined (union) with those of `10X_DAPI_Muscle_Nuc_V10`. See the pipelines repository.

## Limitations

- The training images are not deposited (confidential data reserved for a separate study); the evaluation above is the public measure of its performance.
- The model was trained on canine muscle; in the manuscript it was applied to mouse muscle, to hematoxylin-only BaseScope sections at 40X, not to the 20X H&E images it was trained on.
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
