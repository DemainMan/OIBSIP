# Task 5 — Sales Prediction Using Python

**Intern:** Aphile Ashley Ngubeni · **Track:** Data Science · Oasis Infobyte (OIBSIP)

**Status:** **In progress** — I ran the notebook from a fresh kernel using my project `.venv` and the genuine ISLR `Advertising.csv`. I verified the data path, the 160/40 train/test split, and the model results. All five figure files were generated. I still need to visually review the figures and confirm my interpretation. My demo, LinkedIn post, and final submission checks remain open.

## Objective

I predict Sales from TV, Radio, and Newspaper advertising budgets. I compare Linear Regression with a Random Forest Regressor using the same reproducible train/test split.

## Dataset and source

- **Dataset:** The classic `Advertising.csv` used in *An Introduction to Statistical Learning*.
- **Official resource page:** [ISLR resources](https://www.statlearning.com/resources-first-edition)
- **Direct CSV:** [Advertising.csv](https://www.statlearning.com/s/Advertising.csv)
- **Local path from the repository root:** `DataScience-Task5-SalesPrediction/data/Advertising.csv`
- The file has 200 data rows and five columns: an unnamed index column, `TV`, `radio`, `newspaper`, and `sales`. I verified the unnamed column is the sequence 1–200 and exclude it from modelling.
- The source page links to the CSV but does not state a separate CSV licence there. I have downloaded the file for local analysis, but I have not added the raw CSV to the public repository while I review the applicable data-use terms.

## Data inspection

- **Raw shape:** 200 rows × 5 columns (`Unnamed: 0`, `TV`, `radio`, `newspaper`, `sales`)
- **Analysis fields:** TV, Radio, Newspaper, Sales
- **Missing values:** 0 in the analysis fields
- **Duplicate rows:** 0 in the analysis fields
- **Train/test split:** 160 training markets and 40 held-out test markets (`test_size=0.20`, `random_state=42`)

## Methods

1. I checked the headers, data types, missing values, duplicates, and descriptive statistics.
2. I verified that the unnamed column is a sequential row index and excluded it from the model features.
3. I explored the data with a pair plot, three channel-versus-sales scatter plots, and a Pearson correlation heatmap.
4. I fitted Linear Regression and a 300-tree Random Forest Regressor using the training data only.
5. I evaluated both models on the same held-out test set using MAE, RMSE, and R².
6. I generated a Random Forest residual plot and compared the Linear Regression coefficients with the Random Forest feature importances.

## Findings from my 80/20 split

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest Regressor | 0.6131 | 0.7403 | 0.9826 |

On this split, the Random Forest had lower MAE and RMSE and higher R². This is a split-specific result; it does not guarantee that the Random Forest will perform better on other samples.

The simple correlations with Sales were approximately **0.782 for TV**, **0.576 for Radio**, and **0.228 for Newspaper**. In the fitted Linear Regression, the Radio coefficient was about **0.1892**, the TV coefficient about **0.0447**, and the Newspaper coefficient about **0.0028**. The Random Forest importances were about **0.625 for TV**, **0.362 for Radio**, and **0.013 for Newspaper**.

These are model-specific predictive associations. They do not prove that an advertising channel caused a change in sales.

## Limitations

- I evaluated one 40-market holdout from a 200-row dataset; results can vary across splits.
- I did not tune hyperparameters or perform repeated cross-validation.
- The data is observational; coefficients, correlations, and feature importances do not establish causation.
- This illustrative dataset may not represent current markets. I would need relevant, newer data before making present-day recommendations.
- I still need to visually review the generated figures and confirm that I can explain my interpretation in my own words.

## How I run the notebook

1. I download the genuine `Advertising.csv` from the official ISLR link above and place it at `DataScience-Task5-SalesPrediction/data/Advertising.csv` when working from the repository root. When working from the Task 5 folder, the relative path is `data/Advertising.csv`.
2. I activate the project virtual environment from the repository root:

   ```bash
   source .venv/bin/activate
   ```

3. I select the project `.venv` as the notebook kernel, restart the kernel, and run all cells from top to bottom.

I also verified a fresh terminal run from the repository root with the `.venv` kernel. It completed without a notebook error, used the expected local CSV path, and produced the results recorded above.

## Output figures

The notebook generated these five files in `DataScience-Task5-SalesPrediction/figures/`:

- `task5_pairplot.png`
- `task5_sales_vs_channels.png`
- `task5_correlation_heatmap.png`
- `task5_random_forest_importance.png`
- `task5_random_forest_residuals.png`

I have confirmed that the files were generated and saved. I have **not yet marked the visual review complete**.

## Submission tracking

- [x] I downloaded the genuine CSV from the ISLR source into the local Task 5 data folder.
- [x] I checked the local CSV header and row count.
- [x] I reran the notebook from a fresh kernel using my project `.venv`.
- [x] I verified the 160/40 split and the model results recorded above.
- [x] The run generated and saved all five Task 5 figures.
- [ ] I visually reviewed each figure for readability, correct labels, and clipping.
- [ ] I reviewed the results and confirmed I can explain my interpretation in my own words.
- [ ] I reviewed applicable data-use terms before considering whether to commit the raw CSV.
- [ ] I recorded the Task 5 demo.
- [ ] I published the LinkedIn post with the official tag and `#oasisinfobyte`.

The Task 5 analysis run and its outputs have been verified, but **Task 5 is still in progress** until the remaining review and submission items are addressed.