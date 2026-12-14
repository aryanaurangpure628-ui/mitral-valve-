# Mitral valve leaflet segmentation and 3D reconstruction from 3D TEE

Code and result tables for the paper *AI-Based Segmentation and Patient-Specific 3D Reconstruction of the
Mitral Valve from 3D Transesophageal Echocardiography* (Aurangpure and Pacharaney).

The workflow turns a 3D TEE volume into (1) a posterior/anterior leaflet segmentation, (2) a surface mesh in
millimetres, and (3) a signed leaflet displacement relative to a proxy annular plane. It also contains
BUA-3D U-Net, an exploratory extension with boundary and uncertainty components, a plain 3D U-Net baseline and
three single-component ablations.

**Research prototype. Not for clinical use. The annular plane is a geometric proxy that has not been validated
against manual annulus landmarks.**

## Data
Not included. Download MVSeg2023 yourself (Hugging Face: `pcarnahan/MVSeg2023`; Synapse ID `syn51186045`) and accept its
terms. Split used: 105 train / 30 validation / 40 test volumes, seed 42.

## Layout
- `src/mvlib.py` : preprocessing, metrics, mesh extraction, annulus proxy and plotting helpers
- `src/mvtrain.py` : data loading, the residual U-Net, training and per-case evaluation of the first model
- `src/bua.py` : BUA-3D U-Net, losses, test-time augmentation, topology repair, robust annulus, QC tiers, figures
- `notebooks/BUA3D_Upgrade_resume.ipynb` : the notebook used to train and evaluate (JupyterLab, single GPU)
- `results/tables`, `results/logs`, `results/figures` : per-case results, training logs and figures behind the paper

## Setup
```
pip install -r requirements.txt
```
Tested on one RTX 3050 laptop GPU (4.3 GB), Windows, Python 3. Set the data and output paths in the first cells of the
notebook, then run the cells in order.

## Weights
Trained checkpoints are not stored in this repository (file size). They are attached to the release / Zenodo record
`<ADD DOI>`.

## Results (test set, 40 volumes, one seed)
| Model | Dice | HD95 (mm) | ASD (mm) |
|---|---|---|---|
| Residual U-Net (first model) | 0.837 | 4.04 | 0.64 |
| Plain 3D U-Net | 0.838 | 4.13 | 0.63 |
| BUA-3D U-Net | 0.845 | 3.81 | 0.59 |

Single training run per model; differences of a few thousandths in Dice are within expected seed noise.

## Citation
See `CITATION.cff`.
