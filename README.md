# Cross-Regional Sentinel-1 Flood Segmentation

Research notebooks comparing a compact U-Net with a fine-tuned TerraMind geospatial foundation model for cross-regional flood segmentation using Sentinel-1 SAR data.

This repository accompanies the conference paper:

> **Training-Event Selection and Input Design for Cross-Regional Sentinel-1 Flood Segmentation: A Controlled Comparison of a U-Net and a Geospatial Foundation Model**

## Overview

The study evaluates models using a leave-one-event-out protocol across the 11 flood events in Sen1Floods11. It examines:

- Training-event subset selection
- Sentinel-1 polarization configurations
- Augmentation strategies
- U-Net and TerraMind cross-regional generalization
- Event-level IoU, Dice, precision, and recall

## Notebooks

| Notebook | Purpose |
|---|---|
| [`01_unet_training.ipynb`](01_unet_training.ipynb) | U-Net training, event-selection experiments, polarization comparisons, and augmentation experiments |
| [`02_terramind_training.ipynb`](02_terramind_training.ipynb) | TerraMind fine-tuning and comparison with the U-Net baselines |

## Dataset

The experiments use the hand-labelled Sentinel-1 subset of **Sen1Floods11**, comprising 446 labelled image chips from 11 flood events.

Obtain the dataset from the [official Sen1Floods11 repository](https://github.com/cloudtostreet/Sen1Floods11) and comply with its terms of use. Update dataset paths in the notebooks before execution.

## Reproduction

The notebooks are designed for Kaggle, Google Colab, or a local Jupyter environment with GPU support.

1. Use a GPU-enabled Python environment and install the required notebook dependencies.
2. Download Sen1Floods11 and update the data paths in the notebooks for your environment.
3. Run `01_unet_training.ipynb` to generate the U-Net results and event-selection files.
4. Make `results_loeo.csv` and `picks_loeo.json` available to `02_terramind_training.ipynb` as an input dataset.
5. Run `02_terramind_training.ipynb`. A GPU and internet access are required to download TerraMind weights.

Core dependencies include:

- NumPy and pandas
- PyTorch
- Rasterio
- Segmentation Models PyTorch
- TerraTorch
- Matplotlib and Seaborn

Exact package versions may vary according to the execution environment.

## Evaluation Summary

| Model | Mean held-out IoU |
|---|---:|
| Tuned U-Net | 0.548 |
| All-events U-Net baseline (VV + VH) | 0.539 |
| TerraMind-base | 0.559 |

The difference between the tuned U-Net and TerraMind-base was -0.011 IoU (95% CI: -0.046 to 0.024). Performance differences were not statistically significant under the 11-event protocol. The arid flood events Pakistan and Somalia remained challenging for all models.

## Citation

Bonafilia, D., Tellman, B., Anderson, T., and Issenberg, E., “Sen1Floods11: A Georeferenced Dataset to Train and Test Deep Learning Flood Algorithms for Sentinel-1,” *CVPR Workshops*, 2020.

## License

No license has been added to this repository. Reuse or redistribution of the code or notebooks should be discussed with the repository owner.
