# Binary Intrusion Detection on CIC-IDS2017 — WM9PH-15 AICS Coursework

Machine learning pipeline that classifies network traffic flows as **normal (BENIGN)** or **malicious (any attack)**, using the CIC-IDS2017 dataset. Two models are trained and compared: Random Forest and XGBoost.

This repository accompanies the post-module assessment for *WM9PH-15 — Artificial Intelligence for Cyber Security*. The full report is written inside the notebook, alongside the code.


> **Repository:** `https://github.com/obsidian77/aics-cicids2017-pma.git`


---

## Repository contents

| File | Description |
|---|---|
| `AICS_report_notebook.ipynb` | The full report and the complete pipeline. Report text is in the markdown cells; the code cells run the analysis. |
| `cicids2017_sample_20pct.csv.gz` | The 20% stratified sample used in this work (~47 MB, gzip-compressed). The notebook reproduces every result from this single file. |
| `xgb_model.joblib` | The selected trained model (XGBoost). |
| `rf_model.joblib` | The comparison trained model (Random Forest). |
| `feature_cols.joblib` | The ordered list of feature columns. Ensures a reloaded model receives columns in the exact training order. |

---

## Data

The full **CIC-IDS2017** dataset is publicly available from the Canadian Institute for Cybersecurity:
https://www.unb.ca/cic/datasets/ids-2017.html

The full corpus (2.83 million flows across eight CSV files) is too large to host here. This repository instead contains a **20% stratified sample** (513,889 rows), drawn within each attack class so that all rare classes are fully retained. Duplicate flows were removed before sampling to prevent train/test leakage.

The notebook runs in two modes automatically:
- If `cicids2017_sample_20pct.csv.gz` is present, it loads the sample and reproduces all results.
- If the eight raw CSV files are present instead, it regenerates the sample from scratch (with a fixed seed) and saves it.

> **Reference:** Sharafaldin, I., Lashkari, A.H. and Ghorbani, A.A. (2018) 'Toward generating a new intrusion detection dataset and intrusion traffic characterization', *ICISSP 2018*.

---

## How to run

1. Clone the repository (replace the URL with your own):
   ```bash
   git clone https://github.com/obsidian77/aics-cicids2017-pma.git
   cd aics-cicids2017-pma
   ```

2. Install the dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn xgboost joblib jupyterlab
   ```
   On macOS, XGBoost also needs the OpenMP runtime:
   ```bash
   brew install libomp
   ```

3. Launch Jupyter and open the notebook:
   ```bash
   jupyter lab AICS_report_notebook.ipynb
   ```

4. Run all cells top to bottom. The notebook loads the sample, performs EDA, engineers features, trains and tunes both models, evaluates them, and saves the trained models.

The pipeline runs on standard hardware (approx. 16 GB RAM, no GPU required) and uses a fixed random seed (`RANDOM_STATE = 42`) for reproducibility.

---

## Headline results (held-out test set)

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Random Forest | 0.9950 | 0.9946 | 0.9948 | 0.9999 |
| **XGBoost (selected)** | 0.9936 | 0.9993 | **0.9964** | 1.0000 |

XGBoost was selected on validation F1. It catches more attacks (higher recall) at the cost of slightly more false alarms — the preferable trade-off for an intrusion detection system, where a missed attack is costlier than a false alert. Detection is near-perfect on volumetric attacks (DoS, DDoS, PortScan) but weaker on Infiltration, which mimics benign traffic and is extremely rare.

> Exact figures may vary by a handful of flows across machines, because Random Forest training with parallel jobs is mildly non-deterministic. The numbers above are from the reference run.

---

## Using the trained models

```python
import joblib, pandas as pd

model = joblib.load('xgb_model.joblib')
feature_cols = joblib.load('feature_cols.joblib')

# X must contain the same engineered features, in the same order:
predictions = model.predict(X[feature_cols])   # 0 = benign, 1 = malicious
```

> **Version note.** `joblib` model files are tied to the library versions used to create them. If your scikit-learn or XGBoost version differs significantly, loading may warn or fail. 

---

