# Adversarial Robustness Evaluation and Internal Failure Analysis of TabNet and NODE Intrusion Detection Models

Code and results for the bachelor's thesis by **Pushpak Samuel Kumar Pedapati** and **Lohitha Naga Gayathri Yarram**, Blekinge Institute of Technology (BTH), June 2026. Supervisor: Dr. Milena Angelova.

**Publication:** [Read the thesis on DiVA](https://bth.diva-portal.org/smash/record.jsf?pid=diva2%3A2085457)

The project trains two deep learning intrusion detection models on clean network traffic, attacks them with FGSM and PGD, and measures both the loss in detection performance and the changes in internal model behaviour.

**Research questions**

- **RQ1:** How do adversarial attacks affect the robustness and failure behaviour of the TabNet and NODE models across multiple intrusion detection datasets?
- **RQ2:** Which internal model behaviours and conditions are most strongly associated with detection failures under attack?

## Key findings

- **UNSW-NB15:** both models degrade substantially. Under FGSM, the false negative rate (FNR) rises from 0.33 to 0.54 for TabNet and from 0.26 to 0.54 for NODE.
- **WUSTL-HDRL-2024:** both models stay almost unchanged, with accuracy of at least 0.9987 in every setting.
- **CICIDS2017:** the models diverge sharply. Under FGSM, TabNet accuracy falls from 0.92 to 0.88, while NODE falls from 0.91 to 0.33.
- **FGSM reduces accuracy at least as much as PGD in every case.** With the settings used, PGD can move at most 5 × 0.01 = 0.05 from its random start, so it may not use the full ε = 0.1 budget.
- High clean accuracy does not by itself indicate robustness.

## Results

Lower is better for FNR and misclassification rate. Confidence is the mean maximum softmax probability. Changes are relative to the same model's clean baseline.

### UNSW-NB15

| Setting | Model | Accuracy | FNR | Misclassification | Confidence | Accuracy change | FNR change | Confidence drop |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Clean | TabNet | 0.8225 | 0.3251 | 0.1775 | 0.9044 | – | – | – |
| Clean | NODE | 0.8513 | 0.2575 | 0.1487 | 0.9211 | – | – | – |
| FGSM | TabNet | 0.6823 | 0.5409 | 0.3177 | 0.8751 | -0.1402 | +0.2158 | 0.0293 |
| FGSM | NODE | 0.6727 | 0.5391 | 0.3273 | 0.8994 | -0.1786 | +0.2816 | 0.0217 |
| PGD | TabNet | 0.7457 | 0.4524 | 0.2543 | 0.8847 | -0.0768 | +0.1273 | 0.0197 |
| PGD | NODE | 0.7481 | 0.4209 | 0.2519 | 0.9046 | -0.1032 | +0.1634 | 0.0165 |

![UNSW-NB15 results](results/dataset1/comparison/unified_results.png)

### WUSTL-HDRL-2024

| Setting | Model | Accuracy | FNR | Misclassification | Confidence | Accuracy change | FNR change | Confidence drop |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Clean | TabNet | 0.9990 | 0.0029 | 0.0010 | 0.9980 | – | – | – |
| Clean | NODE | 0.9989 | 0.0025 | 0.0011 | 0.9978 | – | – | – |
| FGSM | TabNet | 0.9989 | 0.0033 | 0.0011 | 0.9962 | -0.0001 | +0.0004 | 0.0018 |
| FGSM | NODE | 0.9987 | 0.0025 | 0.0013 | 0.9970 | -0.0002 | 0.0000 | 0.0008 |
| PGD | TabNet | 0.9990 | 0.0029 | 0.0010 | 0.9972 | 0.0000 | 0.0000 | 0.0008 |
| PGD | NODE | 0.9987 | 0.0025 | 0.0013 | 0.9975 | -0.0002 | 0.0000 | 0.0003 |

![WUSTL-HDRL-2024 results](results/dataset2/comparison/unified_results.png)

### CICIDS2017 (MachineLearningCVE)

| Setting | Model | Accuracy | FNR | Misclassification | Confidence | Accuracy change | FNR change | Confidence drop |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Clean | TabNet | 0.9249 | 0.4103 | 0.0751 | 0.9217 | – | – | – |
| Clean | NODE | 0.9124 | 0.3151 | 0.0876 | 0.8380 | – | – | – |
| FGSM | TabNet | 0.8790 | 0.4295 | 0.1210 | 0.8743 | -0.0459 | +0.0192 | 0.0474 |
| FGSM | NODE | 0.3259 | 0.4198 | 0.6741 | 0.7456 | -0.5865 | +0.1047 | 0.0924 |
| PGD | TabNet | 0.8942 | 0.4261 | 0.1058 | 0.8991 | -0.0307 | +0.0158 | 0.0225 |
| PGD | NODE | 0.4218 | 0.3894 | 0.5782 | 0.7346 | -0.4906 | +0.0743 | 0.1034 |

NODE's collapse here comes mostly from benign traffic being flagged as attacks: FNR rises by only about 0.10, while overall misclassification rises by 0.59. Both models also miss a large share of attacks on clean data, which accuracy alone hides.

![CICIDS2017 results](results/dataset3/comparison/unified_results.png)

### Internal behaviour under PGD (RQ2)

| Dataset | Measure | Clean | PGD | Change | Failure link |
|---|---|---:|---:|---:|---:|
| UNSW-NB15 | TabNet feature shift | 0.9594 | 0.8853 | 0.0844 | -0.0932 |
| UNSW-NB15 | TabNet attack probability | 0.3773 | 0.3283 | 0.0490 | 0.3170 |
| UNSW-NB15 | NODE attack probability | 0.4042 | 0.3498 | 0.0544 | 0.3364 |
| UNSW-NB15 | NODE behaviour deviation | 0.9211 | 0.9046 | 0.0165 | 0.3364 |
| WUSTL-HDRL-2024 | TabNet feature shift | 1.7253 | 1.6208 | 0.1045 | 0.0102 |
| WUSTL-HDRL-2024 | TabNet attack probability | 0.0867 | 0.0875 | -0.0008 | -0.0102 |
| WUSTL-HDRL-2024 | NODE attack probability | 0.0864 | 0.0866 | -0.0002 | -0.0249 |
| WUSTL-HDRL-2024 | NODE behaviour deviation | 0.9978 | 0.9975 | 0.0003 | -0.0249 |
| CICIDS2017 | TabNet feature shift | 0.8982 | 0.8392 | 0.0782 | 0.1085 |
| CICIDS2017 | TabNet attack probability | 0.1764 | 0.2047 | -0.0283 | -0.2427 |
| CICIDS2017 | NODE attack probability | 0.2702 | 0.4652 | -0.1950 | -0.7762 |
| CICIDS2017 | NODE behaviour deviation | 0.8380 | 0.7346 | 0.1034 | -0.7762 |

How to read this table:

- **Feature shift** shows mean TabNet feature importance; its change is the mean absolute per-feature difference.
- **Attack probability** is the mean predicted probability of the attack class, labelled "Confidence" in the generated reports. A negative change means the attack pushed predictions towards "attack".
- **Behaviour deviation** is the change in NODE's mean maximum softmax probability.
- **Failure link** is a Spearman correlation with samples that were classified correctly when clean and incorrectly under attack. The two NODE rows share the same value, computed from the change in attack probability.

The change in attack probability is linked to failure more strongly than TabNet's feature shift on UNSW-NB15 and CICIDS2017. The strongest link is NODE on CICIDS2017 (-0.78), where failures coincide with a rising attack probability. On WUSTL-HDRL-2024 all links are close to zero.

| UNSW-NB15 | WUSTL-HDRL-2024 | CICIDS2017 |
|---|---|---|
| ![UNSW-NB15 internal behaviour](results/dataset1/adversarial/internal_behavior_summary.png) | ![WUSTL internal behaviour](results/dataset2/adversarial/internal_behavior_summary.png) | ![CICIDS2017 internal behaviour](results/dataset3/adversarial/internal_behavior_summary.png) |

All plots and text reports are in [`results/`](results/).

> **Note on feature names:** in `tabnet_feature_importance_comparison.png`, the names come from the feature list before correlation filtering, while the values come from the filtered columns. Some bars are therefore labelled with the wrong feature. The magnitudes and the tables above are not affected.

## Method

1. **Preprocessing:** remove identifier columns and duplicates, impute missing values, label-encode categorical features, standardise.
2. **Feature selection:** L1-regularised logistic regression (at most 20 features), then low-variance and correlation (> 0.90) filters.
3. **Training:** both models are trained on clean data only, with a stratified 80/20 train/validation split.
4. **Attacks:** white-box FGSM and PGD on the standardised test features, clipped to the training feature range.
5. **Analysis:** performance, confidence, TabNet feature importance, NODE activations and failure correlations.

| Model | Implementation | Training |
|---|---|---|
| TabNet | `pytorch-tabnet`; `n_d = n_a = 16`, 4 steps, sparsemax | batch 512, up to 40 epochs, patience 8 |
| NODE | `NODEClassifier`: feed-forward network with 3 blocks of Linear(64), BatchNorm, ReLU and Dropout(0.5) | Adam, learning rate 0.001, weight decay 1e-4, batch 1024, up to 40 epochs, patience 8 |

| Attack | ε | Step size α | Iterations |
|---|---:|---:|---:|
| FGSM | 0.1 | – | 1 |
| PGD (random start) | 0.1 | 0.01 | 5 |

## Repository structure

```text
├── run_all.py               # Entry point and experiment configuration
├── REQUIREMENTS.txt
├── LICENSE
├── common/
│   ├── pipeline_runner.py   # End-to-end pipeline
│   ├── preprocessing.py     # Cleaning, encoding, scaling, L1 prefilter
│   ├── feature_selection.py # Variance and correlation filters, ranking
│   ├── model_training.py    # TabNet and NODE training
│   ├── adversarial_core.py  # FGSM and PGD
│   ├── evaluation.py        # Baseline and adversarial evaluation
│   ├── metrics.py           # Metric definitions
│   ├── internal_analysis.py # Feature importance, activations, correlations
│   ├── failure_analysis.py  # Failure characteristics
│   ├── visualization.py     # Plots
│   └── utils.py
├── dataset1/data/           # UNSW-NB15
├── dataset2/data/           # WUSTL-HDRL-2024
└── results/
    └── dataset1|2|3/        # baseline/, adversarial/, comparison/, analysis_summary.txt
```

## Running the experiments

Requires Python 3.10 or later. A CUDA GPU is used if available.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r REQUIREMENTS.txt
```

Two datasets have files that are not in this repository. Download them from their providers and place them here:

| Dataset | Path | In repository |
|---|---|---|
| UNSW-NB15 | `dataset1/data/UNSW_NB15_training-set.csv` | Yes |
| UNSW-NB15 | `dataset1/data/UNSW_NB15_testing-set.csv` | No |
| WUSTL-HDRL-2024 | `dataset2/data/wustl_hdrl_2024.csv` | Yes |
| CICIDS2017 | `dataset3/data/MachineLearningCVE/*.csv` | No |

CICIDS2017 is sampled down to 200,000 rows.

```bash
python run_all.py            # TabNet and NODE
python run_all.py --no-node  # TabNet only
```

Each run **replaces** the contents of `results/dataset1`, `results/dataset2` and `results/dataset3`. The random seed is fixed at 42, but values may differ slightly across hardware and library versions.

## Limitations

- Attacks modify features, not real packets, so the perturbed traffic may not be realisable.
- Only white-box attacks at a single perturbation strength were tested.
- Results come from one random seed, without significance testing.

This work is intended for defensive and educational use.

## Citation

```bibtex
@thesis{pedapati2026adversarial,
  author = {Pedapati, Pushpak Samuel Kumar and Yarram, Lohitha Naga Gayathri},
  title  = {Adversarial Robustness Evaluation and Internal Failure Analysis of TabNet and NODE Intrusion Detection Models},
  school = {Blekinge Institute of Technology},
  type   = {Bachelor's thesis},
  year   = {2026},
  url    = {https://bth.diva-portal.org/smash/record.jsf?pid=diva2%3A2085457}
}
```

## License

The code is released under the [MIT License](LICENSE). The datasets are not covered by it and remain subject to their providers' terms.
