# Diabetes Classification from Health Indicators

A collaborative computer science project at Université Paris-Saclay exploring binary classification of reported diabetes or prediabetes using health, lifestyle and demographic indicators from the BRFSS 2015 survey.

## Key results

The notebook uses 253,680 observations and 21 predictors. The positive class (diabetes or prediabetes) represents 15.76% of the dataset. Class weighting increased positive-class recall from 0.19 to 0.77 for logistic regression, at the cost of lower accuracy and precision.

| Model | Accuracy | Positive precision | Positive recall | Positive F1 |
|---|---:|---:|---:|---:|
| Logistic regression | 84.94% | 0.55 | 0.19 | 0.28 |
| Random forest | 84.31% | — | — | — |
| Weighted logistic regression | 72.89% | 0.34 | 0.77 | 0.47 |
| Weighted random forest | 84.12% | 0.48 | 0.19 | 0.28 |

Results are from the saved notebook outputs, not a new execution.

## Methodology

- Exploratory data analysis and correlation matrix
- Binary target: 0 = no diabetes; 1 = prediabetes or diabetes
- 80/20 train-test split (random state 42)
- StandardScaler fitted on training data for logistic regression
- Logistic regression and random forest, with and without balanced class weights
- Accuracy, precision, recall, F1-score, confusion matrix, ROC curve and random forest feature importance

## Visualizations

### Class distribution

![Class distribution](figures/class-distribution.png)

### Baseline logistic regression confusion matrix

![Baseline logistic regression confusion matrix](figures/confusion-matrix.png)

### Baseline logistic regression ROC curve

![Baseline logistic regression ROC curve](figures/roc-curve.png)

### Random forest feature importance

![Random forest feature importance](figures/feature-importance.png)

## Dataset and setup

Source: [Diabetes Health Indicators Dataset (Kaggle)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), derived from BRFSS 2015.

1. Download `diabetes_012_health_indicators_BRFSS2015.csv` from the dataset page and place it next to the notebook. The dataset is not included in this repository.
2. From the repository root, install the dependencies and start Jupyter:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

3. Open `diabetes_prediction.ipynb` and run the cells in order.

## Limitations

This is an educational classification experiment, not a clinical diagnostic tool or a prospective risk prediction model. Survey associations do not establish causality. Evaluation uses one holdout split, without external validation or cross-validation. The baseline random forest has no fixed random seed, so its results may vary. Dependency versions were not recorded. The notebook introduction mentions sleep duration, but this variable is not present in the actual dataset used. The original notebook and report are preserved as submitted; some statements in them overinterpret associations.

## Authors

- Arnaud Nguyen
- Ayda Şarman

University project, 2026. Original report in French: [docs/original-report.odt](docs/original-report.odt).
