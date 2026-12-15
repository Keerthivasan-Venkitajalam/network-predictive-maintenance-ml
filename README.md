<div align="center">

# Network Predictive Maintenance

### Spotting failing devices and traffic anomalies before they cause downtime

**Isolation Forest flags anomalous traffic on network devices; logistic regression, random forest and XGBoost predict which devices need maintenance.**

[![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](#)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](#)
[![XGBoost](https://img.shields.io/badge/XGBoost-classifier-189FDD?style=for-the-badge)](#)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-1F6FEB?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik00IDRoMTF2MmgtMTF6TTQgOWgxNnYyaC0xNnpNNCAxNGgxNnYyaC0xNnpNNCAxOWgxMXYyaC0xMXoiLz48L3N2Zz4=&logoColor=white)](https://deepwiki.com/Keerthivasan-Venkitajalam/network-predictive-maintenance-ml)

[Method](#method) • [Results](#results) • [Run it](#run-it)

</div>

---

## Method

`Group_4.ipynb` works on `cn_dataset.csv`, per-device traffic and health measurements:

1. **Anomaly detection**: an `IsolationForest` scores every record; the score becomes a feature.
2. **Maintenance prediction**: `LogisticRegression`, `RandomForestClassifier` and `XGBClassifier` predict whether a device needs maintenance.

## Results

Read these with care:

- One classifier reaches 0.97 accuracy on 10,954 test records.
- Another reports **perfect** accuracy, precision, recall and F1 (1.0). A perfect score on real telemetry usually means the label leaks into the features. The anomaly score, computed over all records before the split, is the first thing to check.
- Another reports 0.989 accuracy with precision and recall of **0** for the positive class: it never predicts maintenance, and is right 98.9% of the time only because maintenance is rare.

So the useful result is the 0.97 model. The other two show why accuracy alone is the wrong measure for rare events.

## Run it

```bash
git clone https://github.com/Keerthivasan-Venkitajalam/network-predictive-maintenance-ml.git
cd network-predictive-maintenance-ml
```

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
jupyter notebook Group_4.ipynb
```

The report and slides (`Group_4.pdf`, `Group_4.pptx`) give the full discussion. A group course project; no licence has been chosen, so the default copyright applies.
