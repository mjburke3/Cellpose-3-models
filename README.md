# Cellpose 3 Nuclei Segmentation Models

Custom [Cellpose 3](https://www.cellpose.org/) machine-learning models for segmentation of nuclei in brightfield and fluorescent histological images of skeletal muscle and liver tissue.

> **Citation:** Burke MJ, Yue Y, Han J, et al. Manuscript under review.
> **Archived release (DOI):** https://doi.org/10.5281/zenodo.25732059 (v1.0)
>
> **Model cards:** each model has a Hugging Face-style model card in `model_cards/<model name>/README.md` (training data, procedure, evaluation, settings used in the manuscript and limitations).

> **Version numbers:** the V number of each model is the number of times it was retrained. Each training set holds one more image than was used for training (12 for the DAPI model, 22 for the liver model): that last image was corrected after the final model was saved and serves as its held-out test image.

---

## Models

### 1. `10X_DAPI_Muscle_Nuc_V10`
**Fluorescent DAPI-stained skeletal muscle nuclei — 10X**

Trained to segment nuclei in fluorescence photomicrographs of DAPI-stained skeletal muscle. Trained in 10 human-in-the-loop cycles using consecutive 10X objective magnification images of tibialis anterior and quadriceps muscles from mdx mice.

| Property | Value |
|---|---|
| Modality | Fluorescence |
| Stain | DAPI |
| Tissue | Skeletal muscle (tibialis anterior, quadriceps) |
| Species | Mouse (mdx) |
| Magnification | 10X |
| Training cycles | 10 |
| Base model | Cellpose `nuclei` (`nucleitorch_0`) |
| Mean training-label diameter | 9.2 px (6.3 µm) |
| Pixel size | 0.685 µm/px (Nikon E800, 10X) |
| Input | 3-channel RGB, 1920×1440 px |

---

### 2. `20X_HE_Muscle_Nuc_V27`
**H&E brightfield skeletal muscle nuclei — 20X**

Trained to segment hematoxylin-stained nuclei from greyscale brightfield images of H&E-stained skeletal muscle sections. Trained in 27 human-in-the-loop cycles using consecutive 20X objective magnification brightfield photomicrographs from dystrophic and wild-type canine skeletal muscle.

| Property | Value |
|---|---|
| Modality | Brightfield |
| Stain | Hematoxylin & Eosin (H&E) |
| Tissue | Skeletal muscle |
| Species | Canine (dystrophic + wild-type) |
| Magnification | 20X |
| Training cycles | 27 |
| Base model | Cellpose `nuclei` (`nucleitorch_0`) |
| Mean training-label diameter | 12.3 px (4.3 µm) |
| Pixel size | 0.351 µm/px (Nikon E800, 20X) |
| Input | 3-channel RGB, 1920×1440 px |

---

### 3. `40X_Liver_Nuclei_UnmixColors_V20`
**Color-unmixed hepatic nuclei — 40X**

Trained to segment hepatic nuclei stained with Gill's #1 Hematoxylin. Images are preprocessed using the **CellProfiler UnMixColors module** to extract the hematoxylin channel from brightfield photomicrographs, producing fluorescence-like single-channel images on a dark background. The model was trained in 20 human-in-the-loop cycles on this color-extracted dataset.

| Property | Value |
|---|---|
| Modality | Color-unmixed brightfield |
| Stain | Gill's #1 Hematoxylin |
| Tissue | Liver (hepatic nuclei) |
| Preprocessing | CellProfiler UnMixColors (hematoxylin channel) |
| Magnification | 40X |
| Training cycles | 20 |
| Base model | Cellpose3 `cyto3` |
| Mean training-label diameter | 50.0 px (8.7 µm) |
| Pixel size | 0.175 µm/px (Nikon E800, 40X) |
| Input | Single-channel greyscale, 1920×1440 px |

---

## Usage

### Requirements

```bash
pip install cellpose
```

### Loading a model in Cellpose 3

Select models > add custom torch model to GUI > browse to your model

Or:

```python
from cellpose import models, io

# Load model (replace with path to downloaded model file)
model = models.CellposeModel(pretrained_model='path/to/10X_DAPI_Muscle_Nuc_V10')

# Load and run on an image
img = io.imread('your_image.tif')
masks, flows, styles = model.eval(img, channels=[0, 0])
```

### Preprocessing for `40X_Liver_Nuclei_UnmixColors_V20`

Images must be color-unmixed before running this model. In CellProfiler, use the **UnMixColors** module to extract the hematoxylin channel from brightfield photomicrographs prior to segmentation.

The following absorbance settings were used (3 channels to unmix):

| Channel Name | R | G | B |
|---|---|---|---|
| RedISH | 0.05 | 1 | 1 |
| Exclusion | 1 | 1 | 1 |
| Hematoxylin | preset: *"Hematoxylin and PAS"* | — | — |

The **Hematoxylin** channel output is the image passed to the model.

### Recommended parameters

These parameters were used during training and validation:

| Parameter | Value |
|---|---|
| `flow_threshold` | 0.4 (Cellpose default; the manuscript's muscle pipeline used 0.7) |
| `cellprob_threshold` | 0.0 |
| `channels` | `[3, 0]` (blue nuclei) for the RGB DAPI images, as used in training; `[0, 0]` (greyscale) for single-channel inputs |

### Using with CellProfiler 4 — RunCellpose Plugin

These models can be used in CellProfiler 4 via the [RunCellpose plugin](https://plugins.cellprofiler.org/runcellpose.html). These models were run using the **Docker container method** (Cellpose version v2, Docker image `cellprofiler/runcellpose_with_pretrained:2.3.2`), which does not require a separate Cellpose installation.

To use a custom model in the RunCellpose module:

1. Find the **RunCellpose** module in the CellProfiler pipeline (or add it to a novel pipeline)
2. Under **Docker or Local Cellpose**, select **Docker**
3. Set **Cellpose version** to `v2` and the Docker image to `cellprofiler/runcellpose_with_pretrained:2.3.2`
4. Under **Model**, select **Custom model**
5. Browse to the locally downloaded model file and select the model (e.g. `10X_DAPI_Muscle_Nuc_V10`)
6. Set **Flow threshold** and **Cell probability threshold** (values used in the manuscript: liver model 0.4 / 0.0; muscle models 0.7 / 0.0; see the [pipelines repository](https://github.com/mjburke3/CellProfiler_BaseScopeRED))
7. Set **Expected diameter** to `0` (auto-estimate) or use the model's mean training-label diameter (see the model tables above: 9.2, 12.3 and 50.0 px). These are also shown under **diameter** when loading the models in the Cellpose 3 GUI.  

> **Note for `40X_Liver_Nuclei_UnmixColors_V20`:** The **UnMixColors** module should be run upstream in the pipeline (see absorbance settings above) before passing the image to RunCellpose. 

---

## Training

Human-in-the-loop training (Pachitariu & Stringer 2022) was performed in the Cellpose 3 Python GUI. Each model was initialised from a pretrained Cellpose model (see **Base model** in the tables above). Starting from the base model's predictions on consecutive photomicrographs from each dataset, masks were corrected by hand and the model retrained; this was repeated for the number of cycles shown, until segmentation was judged accurate by visual inspection. Default Cellpose training settings were used. Training ran on a CUDA GPU.

### Software versions

| Software | Version |
|---|---|
| Cellpose (training, GUI) | 3.0.10 (all three models; PyTorch 2.4.0) |
| Cellpose (inference, inside RunCellpose Docker) | 2.3.2 (`cellprofiler/runcellpose_no_pretrained:2.3.2`) |
| CellProfiler | 4.2.6 |
| RunCellpose plugin | CellProfiler-plugins commit `2a17dff` (18 Dec 2025; module revision 7) |
| Python | 3.8.19 (training environment) |
| GPU used for training | NVIDIA RTX A2000 8GB Laptop GPU (all three models) |

### Training data

Training images and their corrected masks (Cellpose `_seg.npy` files) are available at https://doi.org/10.5281/zenodo.25729543.

---

## Validation

During human-in-the-loop training, each new image was first segmented by the model current at that round, which had not been trained on it. The hand corrections logged in each `_seg.npy` file therefore measure that model's detection errors. The last image of each training set was corrected after the final model was saved and was never used for training. The H&E model's training set is not public (confidential data reserved for a separate study), so it was scored separately, in the same way, on held-out canine H&E images and on images from the manuscript dataset. Those evaluation images and masks are available at https://doi.org/10.5281/zenodo.25730676.

| Model | Final model on held-out image | Earlier rounds (median F1, range) |
|---|---|---|
| 10X DAPI muscle (V10) | F1 0.999 (4 of 1,999 nuclei added, none removed) | 0.979 (0.954–0.992), 10 images |
| 40X liver (v20) | F1 0.999 (1 of 342 nuclei added, none removed) | 0.983 (0.863–0.994), 20 images |
| 20X H&E muscle (V27) | Held-out canine H&E (5 images): F1 0.994 (20 of 1,848 nuclei added, 2 removed). Manuscript mouse/xenograft hematoxylin 40X (7 images): F1 0.975 (50 of 1,106 added, 4 removed) | training set not public (confidential data reserved for a separate study); scored separately |

Recall = (final − added) / final; precision = (final − added) / (final − added + removed). Reshaped outlines are not counted, so these figures measure detection, not boundary accuracy. Details are in each model card.

## Intended use and limitations

These models are specific to the stain, magnification, resolution and imaging setup described for each model. They are not validated for other stains, tissues, species or microscopes; we recommend checking segmentation visually, or retraining from these models, before applying them to new datasets.

---

## Authors and acknowledgements

Models developed and trained by Matthew J. Burke ([ORCID](https://orcid.org/0000-0002-9112-5452); Department of Molecular Microbiology and Immunology, School of Medicine, University of Missouri, Columbia, MO). We thank Jonathan Benson and Rae Tordilla for help with manual mask correction during human-in-the-loop training.

## License

MIT License for the models, code and documentation (see `LICENSE`). The models are fine-tuned from Cellpose models, which are distributed under the BSD 3-Clause license. The training images and masks deposited at Zenodo are released under CC BY 4.0.

## References

- Stringer C, Pachitariu M. *Cellpose3: one-click image restoration for improved cellular segmentation.* Nature Methods, 2025. https://doi.org/10.1038/s41592-025-02595-5
- Stringer C, Wang T, Michaelos M, Pachitariu M. *Cellpose: a generalist algorithm for cellular segmentation.* Nature Methods, 2021. https://doi.org/10.1038/s41592-020-01018-x
- Pachitariu M, Stringer C. *Cellpose 2.0: how to train your own model.* Nature Methods, 2022. https://doi.org/10.1038/s41592-022-01663-4
- Stirling DR, Swain-Bowden MJ, Lucas AM, Carpenter AE, Cimini BA, Goodman A. *CellProfiler 4: improvements in speed, utility and usability.* BMC Bioinformatics 22, 433 (2021). https://doi.org/10.1186/s12859-021-04344-9
- Burke MJ, Yue Y, Han J, et al. Manuscript under review.
