# Predictive Maintenance for Aircraft Engines: Remaining Useful Life Prediction

Course project notebook that predicts the **remaining useful life (RUL)** of turbofan engines from sensor data (NASA C-MAPSS, FD001 subset). It covers the problem statement, exploratory data analysis, leakage-free data preparation, a mean baseline, linear regression, XGBoost and an LSTM, systematic parameter experiments, test evaluation (RMSE and NASA score), and engineering recommendations.

## **Group 9**

## **Team members:** *(Muhammad Areeb (202510930), Safa Ansari (202510890))*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/officialar33b/ISE-518-Final-Project/blob/dev/Aircraft_Engine_RUL_Project.ipynb)


---

## Repository structure

```
.
├── Aircraft_Engine_RUL_Project.ipynb   # the full project notebook
└── README.md                           # this file
```

## Data

No setup is needed. The notebook reads the three files straight from a public URL. It does not use Google Drive, file uploads or any login:

- `PM_train.txt`: 100 engines run to failure (training)
- `PM_test.txt`: 100 engines stopped before failure (test)
- `PM_truth.txt`: true RUL at the last cycle of each test engine

These are the files of the Kaggle dataset used in the project ([Aircraft Predictive Maintenance](https://www.kaggle.com/code/sharanharsoor/aircraft-predictive-maintenance)), which is the FD001 subset of NASA's [CMAPSS Jet Engine Simulated Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data). Kaggle needs a login, so the notebook reads an identical public copy on GitHub instead. `DATA_URL` in Section 2 is pinned to one fixed commit, so the files cannot change:

```python
DATA_URL = "https://raw.githubusercontent.com/officialar33b/ISE-518-Final-Project/data/"
```

## How to run

1. Open the notebook in Google Colab, either with the badge above or via *File → Open notebook → GitHub*.


2. Optional: *Runtime → Change runtime type → GPU* makes the LSTM part faster. CPU works fine.
3. *Runtime → Run all*.

The first code cell installs or confirms the required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `plotly`, `scikit-learn`, `xgboost`, `torch`). They are all preinstalled on Colab, so this step is quick.

**Runtime:** about 10–15 minutes on a standard Colab CPU. Most of the time goes to the cross-validation experiments in Section 11 and the LSTM training.

**Reproducibility:** a fixed random seed (`SEED = 42`) is used for the data split, cross-validation, XGBoost and PyTorch. XGBoost and PyTorch versions can differ slightly between Colab updates, so the last decimal of some results may change between runs on different library versions.

## Notebook outline

| Section | Content |
|---|---|
| 1 | Problem statement, objectives, formulation, P-diagram |
| 2 | Setup and data loading from the public URL |
| 3–7 | Exploratory data analysis: data quality, univariate, multivariate, time-series trends, dashboards (static, and an interactive engine health monitor) |
| 8 | Data preparation: features, capped RUL target, windows, engine-wise split, scaling fitted on training engines only |
| 9 | Related work and choice of methods |
| 10 | Mean baseline, linear regression, XGBoost (validation) |
| 11 | Parameter experiments: window length × RUL cap, XGBoost settings, LSTM hidden size |
| 12 | Final test evaluation, comparison with published results, error analysis, feature importance |
| 13 | Maintenance trigger rule, assumptions, limitations, recommendations |
| 14 | AI use disclaimer |
| 15 | References |

## Data source and attribution

- A. Saxena, K. Goebel, D. Simon, and N. Eklund, "Damage propagation modeling for aircraft engine run-to-failure simulation," *PHM08*, 2008.
- NASA Prognostics Center of Excellence, *CMAPSS Jet Engine Simulated Data*, NASA Open Data Portal.
- S. Harsoor, *Aircraft Predictive Maintenance*, Kaggle (FD001 in the `PM_train` / `PM_test` / `PM_truth` format from Microsoft's Azure predictive maintenance template).

The data is simulated and public. No private or employer data is used.

## AI use

Generative AI was used during this project to help draft code, notebook text and the written report, and to check data sources and references. The team reviewed the material, ran the notebook and is responsible for the final content and results.

