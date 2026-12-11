# Chronic Kidney Disease Classification

CO2 Machine Learning and Pattern Recognition project at Zurich University of Applied Sciences (ZHAW), by Jyothi Sree Adluru and Rishyanth Reddy Mekala.

The [Jupyter notebook](CKD_Analysis_2026.ipynb) compares logistic regression, random forest, and scikit-learn gradient boosting for classifying chronic kidney disease (CKD) from routine clinical measurements. It uses a stratified 320/80 train-test split and five-fold stratified cross-validation on the training set. Imputation and encoding are fitted inside each model pipeline.

## Results

| Model | Correct on the 80-record test set | Test ROC-AUC |
| --- | ---: | ---: |
| Logistic regression | 79 | 0.9987 |
| Random forest | 78 | 0.9993 |
| Gradient boosting | 80 | 1.0000 |

Logistic regression had the highest mean training-set cross-validation ROC-AUC. On the held-out split, gradient boosting correctly classified one more record. Missing-value indicators alone reached a cross-validation ROC-AUC of 0.862. All 400 records came from one hospital, so these results describe internal performance.

## Run the notebook

From the repository directory, with Conda installed:

```bash
conda env create -f environment.yml
conda activate ckd-ml
python -m ipykernel install --sys-prefix --name ml2026 --display-name "ML2026 (Python 3.14)"
jupyter lab CKD_Analysis_2026.ipynb
```

Select the ML2026 kernel and run all cells. Keep the notebook and the CSV in the same directory.

## Dataset and attribution

The [included CSV](chronic_kidney_disease.csv) is the unchanged public download of the [UCI Chronic Kidney Disease dataset](https://doi.org/10.24432/C5G020) by Rubini, Soundarapandian, and Eswaran (2015). It contains 400 records with 24 predictors and one outcome. After label cleanup, 250 records are labeled CKD and 150 non-CKD. The dataset is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Next experiment: external validation

The planned external cohort is [UCI dataset 857, Risk Factor Prediction of Chronic Kidney Disease](https://doi.org/10.24432/C5WP64). It contains 200 records from Enam Medical College in Bangladesh. The released binary label marks 128 as CKD and 72 as non-CKD. Some measurements are recorded as ranges where the development dataset uses exact values. Four records labeled non-CKD also have a stage 4 code, so the outcome definition needs clarification.

1. Verify the outcome labels, measurement units, and encodings in both datasets. Use only comparable predictors and exclude the duplicate outcome field, CKD stage, and GFR from the shared feature set.
2. Develop the shared-feature models on the original UCI cohort. Freeze preprocessing, model settings, and any decision threshold before scoring the Bangladesh cohort.
3. Report external ROC-AUC, sensitivity, and specificity with uncertainty intervals, and compare them with internal estimates for the same shared-feature models.

External validation is planned. The table above reports the original hospital's held-out results.
