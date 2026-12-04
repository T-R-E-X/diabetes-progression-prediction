# Diabetes Progression Score Prediction

**University:** East West University, Department of CSE  
**Course:** CSE303 — Statistics for Data Science (Fall 2026)  
**Project type:** Supervised machine learning — regression

> **Educational project only.** This is not a clinical diagnosis system and must not be used for medical decision-making.

## Objective

Predict a quantitative measure of diabetes disease progression one year after baseline, using ten numerical input features. A Linear Regression model is compared against a simple mean baseline on held-out test data.

## Dataset

- **Name:** Diabetes dataset (`sklearn.datasets.load_diabetes`)
- **Size:** 442 observations, 10 numerical input features, 1 numerical target
- **Features:** `age`, `sex`, `bmi`, `bp`, `s1`, `s2`, `s3`, `s4`, `s5`, `s6`
- **Target:** disease progression one year after baseline (range 25–346)
- **Missing values:** none
- **Scaling:** the features are already mean-centred and scaled by scikit-learn, so no additional scaling is applied
- **Original source:** https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html
- **Scikit-learn documentation:** https://scikit-learn.org/stable/datasets/toy_dataset.html
- **Associated paper:** B. Efron, T. Hastie, I. Johnstone and R. Tibshirani, "Least Angle Regression," *Annals of Statistics*, 2004.

No dataset download is needed. The data is loaded directly from scikit-learn when the notebook runs.

## Repository Contents

| File / folder | Description |
|---|---|
| `CSE_303_MINI_PROJECT.ipynb` | Main notebook: EDA, split, baseline, model, evaluation, error analysis |
| `requirements.txt` | Python libraries needed to run the notebook |
| `figures/` | Plots and result tables saved by the notebook (created when the notebook runs) |
| `README.md` | This file |

## Required Libraries

`pandas`, `matplotlib`, `scikit-learn`, and `notebook` (to open the `.ipynb` file). Python 3.9 or newer is recommended.

## How to Run

**Option 1 — Local computer**

1. Download or clone this repository.
2. Open a terminal (PowerShell on Windows) in the project folder.
3. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```
   jupyter notebook
   ```
5. Open `CSE_303_MINI_PROJECT.ipynb` and choose **Kernel → Restart & Run All**.

**Option 2 — Google Colab**

1. Go to https://colab.research.google.com and upload `CSE_303_MINI_PROJECT.ipynb`.
2. Choose **Runtime → Run all**. The required libraries are already installed in Colab.

Running the notebook recreates every table and figure used in the report and slides. They are saved in the `figures/` folder.

## Workflow

1. Load and inspect the dataset
2. Exploratory data analysis: missing-value check, descriptive statistics, target histogram, feature-correlation bar chart
3. Reproducible 80/20 train/test split (`random_state=42`): 353 training and 89 test observations
4. Baseline: `DummyRegressor(strategy="mean")`, which predicts the training-set mean
5. Model: `LinearRegression`, trained on the training set only
6. Evaluation on the held-out test set: MAE, RMSE, R²
7. Actual-vs-predicted plot and residual plot
8. Error analysis of the largest prediction errors

No preprocessing is fitted, because the data is complete and already scaled. Nothing from the test set is used during training.

## Results (held-out test set)

| Metric | Baseline (mean) | Linear Regression |
|---|---:|---:|
| MAE | 64.006 | 42.794 |
| RMSE | 73.222 | 53.853 |
| R² | -0.012 | 0.453 |

Linear Regression outperforms the baseline on all three metrics and explains about 45.3% of the variation in the test target. It still makes large errors on some observations, with a largest absolute error of 154.49.

## Team Members

| Name | Student ID |
|---|---|
| Md Ediar Farhan | 2024-1-60-172 |
| Solyman Rowshon Zihad | 2024-1-60-174 |

## Team Contributions

- **Md Ediar Farhan:** [Handled the coding process and github uploads]
- **Solyman Rowshon Zihad:** [Handled the report writing and Presentation Slides]

## Repository

GitHub: https://github.com/T-R-E-X/diabetes-progression-prediction
