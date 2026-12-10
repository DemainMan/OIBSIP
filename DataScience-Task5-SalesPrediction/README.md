# Task 5 — Sales Prediction Using Python

**Intern:** Aphile Ashley Ngubeni · **Track:** Data Science · Oasis Infobyte (OIBSIP)<br>
**Status:** In progress — I prepared and executed the analysis notebook on the genuine ISLR `Advertising.csv` file. I still need to place the source CSV in my repository, rerun the notebook from a fresh kernel in my `.venv`, review the outputs, and complete the remaining submission items.

## Objective

I predict Sales from TV, Radio, and Newspaper advertising budgets. I compare Linear Regression with a Random Forest Regressor using the same reproducible train/test split.

## Dataset and source

- **Dataset:** The classic `Advertising.csv` used in *An Introduction to Statistical Learning*.
- **Official resource page:** [ISLR resources](https://www.statlearning.com/resources-first-edition)
- **Direct CSV:** [Advertising.csv](https://www.statlearning.com/s/Advertising.csv)
- **Local path:** `DataScience-Task5-SalesPrediction/data/Advertising.csv`
- The official file contains an unnamed first column that I verified is the sequence 1–200; I exclude it as a row index, not as a model feature.
- The ISLR resource page provides the CSV link but does not state a separate CSV licence on that page. I cite the source and have not included the raw CSV in this copy kit. Before committing a raw copy, I will review applicable terms.

## Data inspection

- **Raw shape:** 200 rows × 5 columns (`Unnamed: 0`, `TV`, `radio`, `newspaper`, `sales`).
- **Analysis fields:** TV, Radio, Newspaper, Sales.
- **Missing values:** 0 in all analysis fields.
- **Duplicate rows:** 0 in the analysis fields.
- **Split:** 160 training markets and 40 held-out test markets (`test_size=0.20`, `random_state=42`).

## Methods

1. I checked the actual headers, data types, missing values, duplicates, and descriptive statistics.
2. I verified and removed the sequential index column from the predictor set.
3. I explored the data with a pair plot, three channel-versus-sales scatter plots, and a Pearson correlation heatmap.
4. I fitted Linear Regression and a 300-tree Random Forest Regressor on the training data only.
5. I evaluated both on the same held-out test set using MAE, RMSE, and R².
6. I inspected a residual plot for the Random Forest selected on this split, and compared linear coefficients with Random Forest feature importances.

## Findings from my 80/20 split

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest Regressor | 0.6131 | 0.7403 | 0.9826 |

On this split, I selected the Random Forest because it had lower MAE and RMSE and higher R². This is a split-specific result; it does not guarantee the Random Forest will perform better on other samples.

The simple correlations with Sales were approximately **0.782 for TV**, **0.576 for Radio**, and **0.228 for Newspaper**. In the fitted Linear Regression, the Radio coefficient was about **0.1892**, the TV coefficient about **0.0447**, and Newspaper about **0.0028**. The Random Forest importances were about **0.625 for TV**, **0.362 for Radio**, and **0.013 for Newspaper**. These are model-specific predictive associations, not proof that a channel caused a sales change.

## Limitations

- I evaluated one 40-market holdout from a 200-row dataset; results can vary across splits.
- I did not tune hyperparameters or perform repeated cross-validation.
- The data is observational; coefficients, correlations, and feature importances do not establish causation.
- This illustrative dataset may not represent current markets, so I would need relevant newer data to make present-day recommendations.

## How I run the notebook

1. I download the genuine `Advertising.csv` from the official ISLR link above and place it at `data/Advertising.csv`.
2. From the repository root, I activate `.venv` and open `AphileAshley_Task5.ipynb` in PyCharm/Jupyter.
3. I select the project `.venv` kernel, restart it, and run all cells from top to bottom.
4. I review the generated figures in `DataScience-Task5-SalesPrediction/figures/` and check that the results match this README.

## Submission tracking

- [ ] I placed and reviewed the genuine CSV in the local project and recorded its source
- [ ] I reran the notebook end to end from a fresh kernel in my project `.venv`
- [ ] I reviewed and saved the output figures in my local Task 5 folder
- [ ] I completed my own interpretation/reflection after reviewing the outputs
- [ ] I recorded the Task 5 demo (I plan to handle demos after the task analyses)
- [ ] I published the LinkedIn post with the official tag and `#oasisinfobyte` (I plan to handle posts after the tasks)
