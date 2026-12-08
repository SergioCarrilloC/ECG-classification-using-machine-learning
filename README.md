# Normal-versus-abnormal classification of single-lead ECG with machine learning

Final project for the course *Modelos de Aprendizaje Automático / Redes Neuronales* (MyDCI, FIAD-UABC, 2026-2).
It is the first stage of the master's thesis *Comparative Evaluation of Convolutional Neural Networks and Vision
Transformers for the Classification of Cardiac Pathologies Using Spectro-Temporal ECG Representations*
(director: Dr. Everardo Inzunza González; co-director: Dr. Oscar Adrián Aguirre Castro).

**Author:** Sergio Carrillo Cossío

## Task

Binary classification of 10-s ECG recordings as **normal (NORM)** or **abnormal** (myocardial infarction,
ST/T change, conduction disturbance or hypertrophy) from a **single lead (II) at 100 Hz**, under a
**patient-wise** protocol that prevents data leakage.

## Data

[PTB-XL v1.0.3](https://doi.org/10.13026/kfzx-aw45) (PhysioNet, CC BY 4.0). The dataset is **not** included in
this repository: the notebook downloads it automatically (about 1.8 GB).

- 20,943 recordings from 18,223 patients after excluding records without a diagnostic statement or labelled
  NORM plus another class.
- Hold-out test set: official `strat_fold` 10 (2,107 ECGs).
- Development set: folds 1–9 (18,836 ECGs), with stratified 5-fold cross-validation grouped by patient.

## Models

| Model | Input |
|---|---|
| Logistic regression (baseline) | 18 handcrafted features |
| SVM (RBF kernel) | 18 handcrafted features |
| Random forest | 18 handcrafted features |
| MLP | 18 handcrafted features |
| 1D-CNN (47,297 parameters) | Band-pass-filtered signal (0.5–40 Hz), z-scored per recording |

## Results on the hold-out test set (fold 10)

| Model | Accuracy | Precision | Sensitivity | F1 | MCC | ROC-AUC |
|---|---|---|---|---|---|---|
| Logistic regression | 0.7105 | 0.8197 | 0.6276 | 0.7109 | 0.4465 | 0.7982 |
| SVM (RBF) | 0.7655 | 0.8433 | 0.7205 | 0.7771 | 0.5404 | 0.8527 |
| Random forest | 0.7741 | 0.8265 | 0.7615 | 0.7927 | 0.5476 | 0.8529 |
| MLP | 0.7765 | 0.8099 | 0.7916 | 0.8007 | 0.5465 | 0.8532 |
| **1D-CNN** | **0.8102** | **0.9128** | 0.7356 | **0.8146** | **0.6400** | **0.9009** |

## Repository contents

| File | Description |
|---|---|
| `Proyecto_Final.ipynb` | Complete project in one notebook: download, EDA, partition, pre-processing, models, metrics, figures |
| `requirements.txt` | Exact package versions used |
| `LICENSE` | MIT license |

The notebook is written in Spanish.

## How to run

1. Create an environment with **Python 3.11** and install the dependencies:
   pip install -r requirements.txt
   PyTorch with CUDA 12.8 is installed from the PyTorch index:
   pip install torch==2.11.0 torchvision==0.26.0 torchaudio==2.11.0 --index-url https://download.pytorch.org/whl/cu128
2. Open `Proyecto_Final.ipynb` in Jupyter and run **Kernel → Restart & Run All**.
3. Results are saved to `results/` (CSV and JSON) and figures to `figures/`.

## Reproducibility

- Fixed random seed (42) for Python, NumPy and PyTorch.
- Original run: Windows 11, Intel CPU (12 logical cores), 16 GB RAM, NVIDIA GeForce RTX 5050 Laptop GPU.
- The 1D-CNN was trained on GPU without deterministic cuDNN settings, so its results may vary slightly between
  runs. The scikit-learn models give identical results.

## Citation

Carrillo, S. et al. (2026). *Normal-versus-Abnormal Classification of Single-Lead Electrocardiograms with
Classical Models and a One-Dimensional Convolutional Neural Network under Patient-Wise Validation.* Zenodo.
https://doi.org/10.5072/zenodo.656879

## License

Code released under the MIT license. PTB-XL is distributed by PhysioNet under CC BY 4.0.
