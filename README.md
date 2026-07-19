# Leukemia Subtype Classification (ALL vs AML)

Predicts acute lymphoblastic leukemia (ALL) vs acute myeloid leukemia (AML) from gene expression microarray data (Golub et al., 1999), fetched automatically from OpenML — no manual download needed.

**Why this project is different**

Most clinical ML datasets have many patients and few features. This one is the opposite: ~72 samples, ~7,000 gene expression features. That "small n, large p" shape requires deliberate handling — feature selection fit only on training data, strong regularization, and cross-validation rather than a single train/test split — to avoid a model that memorizes noise instead of real biology.

**Dataset**

Source: OpenML (Golub Leukemia dataset)

Samples: ~72 patients

Features: ~7,000+ gene expression probes

Target: ALL vs AML (binary)

**Methodology**

**Data fetching:** automatic via fetch_openml, with fallback identifiers for robustness

**Feature selection:** ANOVA F-test (top 50 genes), fit on training set only to avoid leakage

**Models:** Logistic Regression (L2), Random Forest, linear SVM

**Split:** 70/30 stratified

**Evaluation:** accuracy, precision, recall, F1, ROC-AUC, confusion matrices

**Validation:** 5-fold stratified cross-validation (feature selection re-fit per fold via Pipeline)

**Results**

All three models perform strongly (see notebook for exact numbers) — expected given how cleanly separable this well-known benchmark dataset is, not necessarily a sign of exceptional modeling.

**How to Run**

1. Open leukemia_prediction.ipynb in Google Colab or Jupyter

2. Run all cells in order (needs internet access for the dataset fetch)

