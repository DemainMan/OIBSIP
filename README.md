# OIBSIP — Oasis Infobyte Data Science Internship

**Intern:** Aphile Ashley Ngubeni<br>
**Track:** Data Science<br>
**Internship start date (offer letter):** 5 October 2026<br>
**Final submission deadline (offer letter):** 15 November 2026<br>
**Public repository:** [DemainMan/OIBSIP](https://github.com/DemainMan/OIBSIP)<br>
**Repository name:** `OIBSIP`

> The task list requires at least 3 of the 5 Data Science tasks. I am working on Tasks 1, 2, and 5.

## Tasks

| # | Task | Folder | Status |
|---|------|--------|--------|
| 1 | Iris Flower Classification | [DataScience-Task1-IrisFlowerClassification](DataScience-Task1-IrisFlowerClassification/) | **In progress — analysis and fresh-kernel run are recorded as verified, and plot files are saved. Demo, LinkedIn post, and final submission checks remain open.** |
| 2 | Unemployment Analysis with Python | [DataScience-Task2-UnemploymentAnalysis](DataScience-Task2-UnemploymentAnalysis/) | **Blocked — candidate source terms and the COVID cutoff are unconfirmed. No CSV has been downloaded or analysed.** |
| 5 | Sales Prediction Using Python | [DataScience-Task5-SalesPrediction](DataScience-Task5-SalesPrediction/) | **In progress — fresh-kernel run and expected metrics verified; five figure files generated. Visual review, personal reflection, demo, LinkedIn post, and final checks remain open.** |

## Progress

### Task 1 — Iris Flower Classification

I use the Iris dataset included with scikit-learn, so no external download is required. The notebook records data inspection, visual exploration, a stratified 80/20 split, two scaled baseline classifiers, held-out evaluation, model comparison, and model selection.

The split contains 120 training flowers and 30 test flowers, with 40 of each species in training and 10 of each in testing. Logistic Regression and K-Nearest Neighbors each classified **28/30 test flowers correctly (93.33%)**. I selected Logistic Regression for this split because its results were more balanced across versicolor and virginica. The Task 1 README records the fresh-kernel run as verified.

The pair plot and box-plot files are saved. Whether any separate screenshots are required still needs to be confirmed. The demo, LinkedIn post, and final submission checks remain open. See the [Task 1 README](DataScience-Task1-IrisFlowerClassification/README.md) for methods, results, figure-path details, and limitations.

### Task 2 — Unemployment Analysis

Task 2 is blocked. I have not downloaded or read a dataset because the candidate source’s usage terms are unverified. I have also not confirmed a pre/post-COVID cutoff, so no analysis or comparison has been run.

I will proceed only after the data source and its terms are approved and I confirm the cutoff. See the [Task 2 README](DataScience-Task2-UnemploymentAnalysis/README.md) for source-verification notes and planned methods.

### Task 5 — Sales Prediction

I downloaded the genuine `Advertising.csv` from the [ISLR resources page](https://www.statlearning.com/resources-first-edition) and placed it locally at:

```text
DataScience-Task5-SalesPrediction/data/Advertising.csv
```

I verified the local file and ran the Task 5 notebook from a fresh kernel using my project `.venv`. The notebook found the CSV at the expected path, created a reproducible 160-row training set and 40-row test set, and completed without a notebook error. The results match the findings in the Task 5 README.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest Regressor | 0.6131 | 0.7403 | 0.9826 |

On this single split, the Random Forest had lower MAE and RMSE and higher R². This is a split-specific predictive result, not a guarantee of performance on other samples.

The fresh run generated five figure files in the Task 5 `figures/` folder. I have confirmed that the files exist, but I still need to visually review them and confirm my personal interpretation of the results. The demo, LinkedIn post, and final submission checks also remain open.

The raw CSV is present in my local project but is not included in the public repository while I review the applicable data-use terms. The ISLR resource page links to the file but does not state a separate CSV licence there. My model results and feature importances are predictive associations; they do not establish that advertising caused a change in sales. See the [Task 5 README](DataScience-Task5-SalesPrediction/README.md) and [Task 5 data README](DataScience-Task5-SalesPrediction/data/README.md) for details.

## Project structure

- `DataScience-Task1-IrisFlowerClassification/`
  - `AphileAshley_Task1.ipynb`
  - `README.md`
  - `data/README.md`
- `DataScience-Task2-UnemploymentAnalysis/`
  - `AphileAshley_Task2.ipynb`
  - `README.md`
  - `data/README.md`
- `DataScience-Task5-SalesPrediction/`
  - `AphileAshley_Task5.ipynb`
  - `README.md`
  - `data/README.md`
  - `figures/`

Each task README describes its objective, source, methods, findings, limitations, and remaining submission work.

## Project setup

```bash
# 1. Clone the repository
git clone https://github.com/DemainMan/OIBSIP.git
cd OIBSIP

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
python -m pip install -r requirements.txt

# 4. Launch Jupyter from the repository root
jupyter notebook
```

Then open the task notebook you want to review and run it from top to bottom. Task 5 also requires the genuine `Advertising.csv` at the local path shown above; the raw CSV is not included in this repository.

## Repository files

- [STUDY_NOTES.md](STUDY_NOTES.md) — notes on concepts I am learning
- [PRACTICE_EXERCISES.md](PRACTICE_EXERCISES.md) — practice problems separate from the internship tasks
- [requirements.txt](requirements.txt) — Python dependencies
- [.gitignore](.gitignore) — files and folders excluded from Git

## Submission checklist

I mark individual items complete only after I have produced or checked them. A checked item does not mean the whole task is complete; unchecked items remain open.

### Repository

- [x] The public repository is named exactly `OIBSIP`
- [x] The repository is public
- [x] The three task folders use the required folder names
- [x] The named Task 1, Task 2, and Task 5 notebooks are present
- [ ] Review `requirements.txt` and `.gitignore` for final accuracy
- [ ] Confirm that no credentials, `.venv`, `__pycache__`, or notebook checkpoints are in Git
- [ ] Confirm whether the extra empty `DataScience-Task1-IrisFlowerClassification/Untitled.ipynb` is needed; remove it only after confirming it is unused

### Task 1 — Iris Flower Classification

- [x] Notebook run from a fresh kernel, as recorded in the Task 1 README
- [x] EDA, train/test split, two classifiers, and held-out evaluation completed
- [x] Chart observations, model comparison, and limitations recorded
- [x] Plot output files saved
- [ ] Confirm whether separate screenshots are required and save them if needed
- [ ] Record the demo with the required two-second title card
- [ ] Publish and link the demo on LinkedIn, tag Oasis Infobyte, and include `#oasisinfobyte`

### Task 2 — Unemployment Analysis

- [ ] Confirm an approved dataset source and its usage terms
- [ ] Confirm the pre/post-COVID cutoff
- [ ] Obtain and inspect the real CSV
- [ ] Run the notebook from a fresh kernel
- [ ] Complete the planned analysis and record observations after charts
- [ ] Write findings and limitations from actual results
- [ ] Save relevant output files
- [ ] Record the demo and complete the LinkedIn post

### Task 5 — Sales Prediction

- [x] Obtain the genuine `Advertising.csv` from the ISLR source and verify it locally
- [x] Run the notebook from a fresh kernel using my project `.venv`
- [x] Verify the 160/40 split and the MAE, RMSE, and R² results
- [x] Complete EDA, compare two regressors, and generate the residual and feature-importance plots
- [x] Record findings and limitations without presenting predictive importance as causation
- [x] Generate and save the five Task 5 figure files
- [ ] Visually inspect all five figures for readability and correct labels
- [ ] Review the findings and confirm I can explain my interpretation
- [ ] Review applicable data-use terms before considering whether to commit the raw CSV
- [ ] Record the demo and complete the LinkedIn post

### Demo videos

One demo is required per task, according to the task-list workflow. Each video should begin with a static title card for the first two seconds showing my full name, Data Science track, and task title, followed by the work running end to end.

- [ ] Task 1 demo recorded, uploaded, and linked here
- [ ] Task 2 demo recorded, uploaded, and linked here
- [ ] Task 5 demo recorded, uploaded, and linked here

### LinkedIn and cohort engagement

- [ ] Post the Task 1 demo on LinkedIn, tag Oasis Infobyte, and include `#oasisinfobyte`
- [ ] Post the Task 2 demo using the same rules
- [ ] Post the Task 5 demo using the same rules
- [ ] Leave substantive comments on at least two cohort interns’ demos

### Final submission

- [ ] Run every required notebook from a fresh kernel and quality-check the repository
- [ ] Prepare the public `OIBSIP` link and demo links for the official form
- [ ] Submit through the official Oasis Infobyte form by 15 November 2026
- [ ] Confirm with the cohort whether earlier task-level dates apply; the offer letter states a one-month period

## Academic integrity

I use tutor guidance and tool assistance only as allowed by the program rules. I report results from the real data used in each task, do not mix practice or synthetic data into internship datasets, and do not mark work complete before I have produced or checked it. Before final submission, I review the notebook methods and results so I can explain the work I am presenting.