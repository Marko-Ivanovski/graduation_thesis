<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/finki-logo-dark.png">
    <img src="assets/finki-logo-light.png" alt="Faculty of Computer Science and Engineering, Ss. Cyril and Methodius University in Skopje" width="600">
  </picture>
</p>

# Graduation Thesis: Classic ML vs. LLMs for Colorectal Cancer Detection from Gut Microbiome Data

Can a large language model beat classic machine learning at detecting colorectal cancer (CRC) from gut bacteria profiles? The thesis first rebuilds the random forest classifier from a meta-analysis of 27 studies ([Pekel, Karcher et al., 2026](https://doi.org/10.1016/j.chom.2026.05.030)) in Python, following the paper's Methods. It then compares tuned classic models and LLMs against that baseline, with the same study-blocked evaluation.

## Phases

| Phase | Goal | Status |
|---|---|---|
| 1 | Rebuild the paper's data preparation from the published profiles | Done |
| 2A | Replicate the paper's random forest | Done |
| 2B | Tune the random forest and compare other classic models | Done |
| 3 | Compare with LLMs: zero-shot and few-shot prompting of Llama 3.2 3B and Llama 3.1 8B | Done |

## Repository layout

```
graduation_thesis/
├── assets/
│   ├── finki-logo-dark.png
│   └── finki-logo-light.png
├── data/
│   ├── processed/
│   │   ├── phase_1/
│   │   │   ├── 02_balanced_subset/
│   │   │   │   └── balanced_samples.csv
│   │   │   └── 03_preprocessing/
│   │   │       ├── labels.csv
│   │   │       └── relab_347.csv
│   │   └── phase_3/
│   │       └── 01_build_prompts/
│   │           ├── few_shot.csv
│   │           ├── folds.csv
│   │           └── profiles.jsonl
│   └── raw/
│       └── zenodo/
│           ├── Metadata.all.samples.tsv
│           └── Relab.all.samples.tsv
├── notebooks/
│   ├── phase_1/
│   │   ├── 01_data_overview.ipynb
│   │   ├── 02_balanced_subset.ipynb
│   │   └── 03_preprocessing.ipynb
│   ├── phase_2/
│   │   ├── phase_2a/
│   │   │   ├── 01_unified_random_forest.ipynb
│   │   │   └── 02_loso_random_forest.ipynb
│   │   └── phase_2b/
│   │       ├── 01_tuned_random_forest.ipynb
│   │       ├── 02_xgboost.ipynb
│   │       ├── 03_elastic_net.ipynb
│   │       ├── 04_svm.ipynb
│   │       └── 05_model_comparison.ipynb
│   └── phase_3/
│       ├── 01_build_prompts.ipynb
│       ├── 02_zero_few_shot.ipynb
│       ├── 02_zero_few_shot_llama-3.1-8b.ipynb
│       ├── 02_zero_few_shot_llama-3.2-3b.ipynb
│       └── 03_comparison.ipynb
├── results/
│   ├── figures/
│   │   ├── phase_1/
│   │   │   ├── 01_data_overview/
│   │   │   │   ├── genus_prevalence.png
│   │   │   │   └── samples_per_study.png
│   │   │   ├── 02_balanced_subset/
│   │   │   │   └── balance_per_study.png
│   │   │   └── 03_preprocessing/
│   │   │       └── normalization_example.png
│   │   ├── phase_2/
│   │   │   ├── phase_2a/
│   │   │   │   ├── 01_unified_random_forest/
│   │   │   │   │   ├── fold_sizes.png
│   │   │   │   │   └── roc_unified.png
│   │   │   │   └── 02_loso_random_forest/
│   │   │   │       ├── loso_per_study.png
│   │   │   │       ├── loso_vs_paper.png
│   │   │   │       └── scv_vs_paper.png
│   │   │   └── phase_2b/
│   │   │       ├── 01_tuned_random_forest/
│   │   │       │   ├── chosen_params.png
│   │   │       │   ├── loso_vs_2a.png
│   │   │       │   └── roc_unified.png
│   │   │       ├── 02_xgboost/
│   │   │       │   ├── chosen_params.png
│   │   │       │   ├── loso_vs_2a.png
│   │   │       │   └── roc_unified.png
│   │   │       ├── 03_elastic_net/
│   │   │       │   ├── chosen_params.png
│   │   │       │   ├── loso_vs_2a.png
│   │   │       │   ├── roc_unified.png
│   │   │       │   └── top_genera.png
│   │   │       ├── 04_svm/
│   │   │       │   ├── chosen_params.png
│   │   │       │   ├── loso_vs_2a.png
│   │   │       │   └── roc_unified.png
│   │   │       └── 05_model_comparison/
│   │   │           ├── loso_by_model.png
│   │   │           └── unified_by_model.png
│   │   └── phase_3/
│   │       ├── 01_build_prompts/
│   │       │   ├── fold_sizes.png
│   │       │   └── prompt_lengths.png
│   │       └── 03_comparison/
│   │           ├── auc_grid.png
│   │           ├── fold_auc.png
│   │           └── roc_curves.png
│   └── tables/
│       ├── phase_2/
│       │   ├── phase_2a/
│       │   │   ├── 01_unified_random_forest/
│       │   │   │   └── unified_auc.csv
│       │   │   └── 02_loso_random_forest/
│       │   │       ├── loso_auc.csv
│       │   │       └── scv_auc.csv
│       │   └── phase_2b/
│       │       ├── 01_tuned_random_forest/
│       │       │   ├── chosen_params.csv
│       │       │   ├── loso_auc.csv
│       │       │   └── unified_auc.csv
│       │       ├── 02_xgboost/
│       │       │   ├── chosen_params.csv
│       │       │   ├── loso_auc.csv
│       │       │   └── unified_auc.csv
│       │       ├── 03_elastic_net/
│       │       │   ├── chosen_params.csv
│       │       │   ├── loso_auc.csv
│       │       │   ├── top_genera.csv
│       │       │   └── unified_auc.csv
│       │       ├── 04_svm/
│       │       │   ├── chosen_params.csv
│       │       │   ├── loso_auc.csv
│       │       │   └── unified_auc.csv
│       │       └── 05_model_comparison/
│       │           └── model_summary.csv
│       └── phase_3/
│           ├── 02_zero_few_shot/
│           │   ├── llama-3.1-8b/
│           │   │   ├── few_shot_scores.csv
│           │   │   ├── run_config.json
│           │   │   ├── timings.csv
│           │   │   └── zero_shot_scores.csv
│           │   └── llama-3.2-3b/
│           │       ├── few_shot_scores.csv
│           │       ├── run_config.json
│           │       ├── timings.csv
│           │       └── zero_shot_scores.csv
│           └── 03_comparison/
│               ├── gains.csv
│               └── summary.csv
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

## Setup

Requires Python 3.14.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
python -m ipykernel install --user --name graduation-thesis --display-name "Python (graduation-thesis)"
jupyter lab
```

The notebooks run on the `graduation-thesis` kernel registered above.

## Data

Harmonized genus-level profiles published with the paper on Zenodo, [record 20310630](https://zenodo.org/records/20310630) (CC BY 4.0). Both files are included in `data/raw/zenodo/`, and the first notebook checks their MD5 checksums.

| File | MD5 |
|---|---|
| `Relab.all.samples.tsv` | `cca9b0b616c721c5655ec1ba8825e260` |
| `Metadata.all.samples.tsv` | `e87644359858f853da198bce3e21b7de` |

## Phase 2B results

Four classic models, each tuned with a nested randomized search whose inner folds are also split by study, so the test studies never influence the chosen settings. All are scored exactly like Phase 2A: unified study-blocked 10×10 CV (AUC of the median over repeats) and leave-one-study-out (LOSO, mean over the 26 studies in the paper's Table S5).

| Model | Unified AUC | Single repeats | LOSO mean |
|---|---|---|---|
| Paper | 0.840 | | 0.851 |
| 2A random forest | 0.808 | 0.802 to 0.807 | 0.836 |
| Tuned random forest | 0.808 | 0.803 to 0.809 | 0.836 |
| XGBoost | **0.819** | 0.800 to 0.818 | **0.840** |
| Elastic net | 0.795 | 0.792 to 0.806 | 0.826 |
| SVM (RBF) | 0.805 | 0.795 to 0.808 | 0.825 |

Only XGBoost beats the 2A forest by more than 2A's repeat spread (0.005). Within one held-out study the models differ by 0.046 on average, while the studies themselves range from 0.60 to 0.92, so the shift between studies limits the AUC more than the choice of model. The full table is `results/tables/phase_2/phase_2b/05_model_comparison/model_summary.csv`.

Every full run of a model notebook logs its settings, search space, git commit and AUCs to a local MLflow store (`mlflow.db` and `mlruns/` at the project root, not tracked by git). To browse the runs:

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

## Phase 3 results

Two Llama models read each sample as text, a list of the genera present with their log10 abundance, and answer "CRC" or "control". The score is the model's probability of "CRC" over those two answers. Nothing is trained. Each model is asked zero-shot (the question alone) and few-shot (4 solved examples from other studies first). All 5,966 samples are scored under 5-fold study-blocked CV, and the intervals come from a 1,000-resample bootstrap. 8B few-shot was fixed as the main configuration before any score was seen.

| Model | Precision | Zero-shot AUC (95% interval) | Few-shot AUC (95% interval) |
|---|---|---|---|
| Llama 3.2 3B Instruct | fp16 | 0.537 (0.522 to 0.551) | 0.519 (0.506 to 0.535) |
| Llama 3.1 8B Instruct | 4-bit NF4 | 0.575 (0.563 to 0.590) | 0.518 (0.505 to 0.534) |

All four configurations are only just above guessing (0.5). The main configuration is 0.30 below XGBoost (0.819) and 0.28 below the weakest Phase 2 model, so the classic models clearly win. The larger model helps only without examples (+0.038), and for 8B the examples lower the AUC (−0.057). The Phase 2 numbers come from 10×10 CV on the same samples, so they are a reference, not a same-fold comparison. The tables are in `results/tables/phase_3/03_comparison/`, and notebook 03 logs one MLflow run per configuration to the same store as Phase 2B.

Phase 3 ran on a single free T4 GPU, which limited it to two models of up to 8B parameters, the 8B in 4-bit, and no fine-tuning. Larger models, fine-tuning and the full 10×10 splits need more GPU time and are left as future work.

## Citation

Pekel, S., Karcher, N., et al. (2026). Meta-analysis reveals microbiome signatures for colorectal cancer that are universal across age groups and sequencing methods. *Cell Host & Microbe*, 34, 1462–1476. https://doi.org/10.1016/j.chom.2026.05.030
