# Malicious URL Classification (Math 540)

Sebastian Lim and Dylan Hahn

Can a model tell a malicious URL from a safe one using only the URL text? We compare a character-level CNN (and a character + word CNN) with a TF-IDF character n-gram + logistic regression baseline.

## Folders

| Folder | What it does |
|---|---|
| Model 1 | Character CNN vs. baseline, random split |
| Model 2 | Same, with the trailing-slash shortcut removed |
| Model 3.4 | Model 3 (deeper char CNN) and Model 4 (char + word CNN), random and hostname splits |
| Model 5 | Multi-site word vocabulary, registered-domain split, seeds, ablations, ensemble |

Each folder has its notebook plus result CSVs and figures (ROC curves, training curves).

## Main result

On websites never seen in training (registered-domain split), test AUC:

| Model | AUC |
|---|---|
| Model 4 (char + word CNN) | 0.930 |
| Model 5 | 0.945 |
| TF-IDF + logistic regression | 0.946 |
| Ensemble (Model 5 + baseline) | 0.955 |

## How to run

Open a notebook on a GPU JupyterHub and run all cells. The dataset (Kaggle "Malicious URL Detection Dataset (Enhanced 2026)") downloads automatically with kagglehub. Model checkpoints (.pt) are not in the repo; the notebooks recreate them.
