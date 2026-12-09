# Malicious URL Classification (Math 540)

Sebastian Lim and Dylan Hahn

Can a model tell a malicious URL from a safe one using only the URL text? We compare character-level CNNs (and a character + word CNN) with a TF-IDF character n-gram + logistic regression baseline, and test them on websites never seen in training.

## Folders

| Folder | What it does |
|---|---|
| Model 1 | Character CNN vs. baseline, random split |
| Model 2 | Same, with the trailing-slash shortcut removed |
| Model 3.4 | Model 3 (char CNN, filter widths 3-6) and Model 4 (char + word CNN). The notebook is set to the hostname split (`SPLIT_BY_DOMAIN = True`); random-split results are in `results_m34.csv` |
| Model 5 | Registered-domain split, multi-site word vocabulary, 3 seeds, ablations, ensemble, ROC convergence and overfitting checks |

## Main result

Test set = websites never seen in training (registered-domain split):

| Model | Test AUC |
|---|---|
| Model 4 (char + word CNN), 3 seeds averaged | 0.930 |
| Model 5, single run (mean ± sd over 3 seeds) | 0.941 ± 0.005 |
| Model 5, 3 seeds averaged | 0.945 |
| TF-IDF + logistic regression (C = 3) | 0.946 |
| Ensemble (Model 5 + baseline) | **0.955** |

- Every stricter split shrank the CNN's lead: random split 0.988 vs. 0.983 → hostname split 0.965 vs. 0.964 → registered-domain split 0.945 vs. 0.946.
- The multi-site word vocabulary (a word must appear on 5+ websites) was the change that helped; mean pooling did not.
- At the same 1% false-positive rate, Model 5 catches more defacement URLs (79% vs. 73%) and the baseline catches far more phishing URLs (40% vs. 21%), so the ensemble is best.
- ROC convergence: Model 5's validation ROC curves stop improving by about epoch 5. After that, training AUC keeps rising (to 0.996) while validation AUC stays at about 0.95: overfitting, which early stopping guards against.
- Limitation: the dataset has noisy labels (for example, 548 ordinary Wikipedia articles and 30 of 33 github.com URLs are labeled phishing).

## Key files in Model 5

- `runs_m5.csv`, `results_per_run_m5.csv`, `results_mean_m5.csv`, `results_std_m5.csv`, `results_ensembles_m5.csv`: all results
- `results_by_category_m5.csv`: per-attack-type AUC and recall at 1% FPR
- `roc_curves_m5.png` (log scale) and `roc_linear_and_log_m5.png` (full + zoomed)
- `training_curves_m5.png`, `roc_convergence_m5.png`, `roc_convergence_m5.csv`: convergence and overfitting

## How to run

Open a notebook on a GPU JupyterHub and run all cells. The dataset (Kaggle "Malicious URL Detection Dataset (Enhanced 2026)") downloads automatically with kagglehub. Model 5 trains 15 models (about 80 minutes); if the kernel restarts afterwards, run the cells above the training cell, skip it, and run the "If the kernel restarted" cell to reload the saved predictions. Model checkpoints (.pt) are not in the repo.
