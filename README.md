# Hybrid IoT Intrusion Detection (RT-IoT2022)

An integrity-aware pipeline that combines unsupervised and supervised learning to detect attacks in real IoT network traffic. The data is audited and cleaned first, then LASSO, PCA and clustering prepare it for SVM and MLP classifiers, which are compared with a fully unsupervised Isolation Forest.

**Team:** Hala Arafat · Halimeh Daas · Shuhd Al-Mahbashi
**Course:** AI for Engineers (1502410), University of Sharjah
**Supervisor:** Prof. Ali Bou Nassif

**Website:** https://halaarafat.github.io/RT-IoT2022-Hybrid-IDS/

## Key results

| | |
|---|---|
| Clean flows | 18,251 of 123,117 |
| Best model | MLP on LASSO features: macro F1 0.9834, accuracy 0.9849, AUC 0.9991 |
| Smallest input | LASSO + PCA: 12 of 81 inputs, macro F1 0.9776 |
| Efficiency (MLP) | 42% fewer weights, about 1.7× faster per flow |
| Clustering | K-Means silhouette 0.662 vs GMM 0.532 |
| Unsupervised baseline | Isolation Forest macro F1 0.8375 |

All scores are on the held-out test set (3,651 flows).

## Repository

| Folder / file | What it contains |
|---|---|
| `code/` | The full pipeline as one Jupyter notebook (Google Colab) |
| `report/` | The final report (PDF) |
| `figures/` | Figures used on the website |
| `index.html` and other `.html` pages | The project website (GitHub Pages) |
| `style.css` | Website styling |
| `requirements.txt` | Python libraries needed to run the notebook locally |

## How to run

**Option 1: Google Colab (no install).**
Open `code/RT-IoT2022_Hybrid_IDS.ipynb` in Colab and choose *Runtime → Run all*. The dataset is downloaded automatically from the UCI repository.

**Option 2: locally.**

```bash
pip install -r requirements.txt
jupyter notebook code/RT-IoT2022_Hybrid_IDS.ipynb
```

## Dataset

RT-IoT2022, UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/942/rt-iot2022

---

AI assistance was used for code debugging and guidance.
