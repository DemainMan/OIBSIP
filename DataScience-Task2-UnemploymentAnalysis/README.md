# Task 2 — Unemployment Analysis with Python

**Intern:** Aphile Ashley · **Track:** Data Science · **Status:** Blocked —
candidate dataset source found, but its usage terms are not verified. No CSV
has been downloaded and no analysis has been run.

## Objective

Analyse unemployment trends in India using the "Unemployment in India"
dataset: inspect and clean it, explore region-wise and time-wise patterns, and
compare pre- vs post-COVID averages with a clearly stated cutoff.

## Dataset and source

I searched for the official Oasis Infobyte Task 2 brief. The task-list text I
could access — a Scribd copy of the "AICTE OASIS INFOBYTE SIP TASK LIST"
(document 765230528) — contains the Task 2 wording and a "DOWNLOAD DATASET FROM
HERE" link, but the accessible text did not expose that link's target. Several
independent copies of the same task list name this candidate source:

- **Candidate source:** <https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india>
- **Candidate file:** `Unemployment in India.csv`
- **Expected local path:** `data/Unemployment in India.csv`

I checked the Kaggle API metadata for that dataset. It reports:

- **Title:** Unemployment in India
- **Files listed:** `Unemployment in India.csv` and
  `Unemployment_Rate_upto_11_2020.csv`
- **Licence:** "Other (specified in description)"
- **Source named in the description:** <https://unemploymentinindia.cmie.com/>

The description does **not** state a usage licence or permission for reuse.
The CMIE page currently displays "Site under reconstruction", so I could not
verify terms there either. I therefore have **not** downloaded the CSV,
inspected its headers, or run any analysis on it. The previously seen
seven-column schema is still unverified and is not treated as authoritative.

**Source status:** BLOCKED — candidate identified, but not approved for use. I need
either an official Oasis Infobyte-hosted copy, explicit permission/terms for
this exact dataset, or my own written confirmation that the Kaggle candidate
may be used.

## Pre/post-COVID cutoff

The official task text I found does not specify a cutoff date. I have **not**
used 1 March 2020 or any other date. A cutoff must be confirmed before the
pre/post calculation is run.

## What I did in this pass

- Searched for the official Task 2 brief and dataset link.
- Checked the candidate Kaggle dataset's metadata, licence label, file names,
  and named source without downloading the CSV.
- Replaced the Task 2 notebook scaffold with a source gate that stops before
  reading data unless the source is approved and a cutoff is confirmed.
- Recorded the source and data requirements in `data/README.md`.

## Tools and environment

- Python 3, project `.venv`
- pandas, numpy, matplotlib, seaborn (scikit-learn only if needed)
- Jupyter notebook: [`AphileAshley_Task2.ipynb`](AphileAshley_Task2.ipynb)

## How to run

1. Read `data/README.md` and resolve the source/terms question.
2. After the source is approved, place the real CSV at
   `data/Unemployment in India.csv`.
3. Activate the project virtual environment and open the notebook.
4. Restart the kernel and run all cells top to bottom.

For now the notebook stops at the source gate and does not read any data.

## Methods (planned, not run)

- Inspect the actual shape, headers, types, missingness, duplicates, and
  descriptive statistics after loading the real CSV.
- Report the actual headers and map the real rate fields; do not assume column
  names.
- Strip whitespace from column names and string values; parse dates and report
  failed conversions rather than silently dropping them.
- Compute region-wise mean unemployment rates and the top ten regions.
- Plot monthly trends for at least three regions.
- Build a correlation heatmap for the actual unemployment, employment, and
  labour-participation rate fields (only if the source contains a genuine
  employment-rate field; no count will be substituted for a rate).
- Compare pre- and post-COVID periods only after a confirmed cutoff, showing
  period counts and labelling the definition.

## Findings

No findings yet. No data were loaded, so there are no charts, tables, or
comparisons to report. I will fill this section only from actual notebook
output after the source and cutoff are approved.

## Limitations

- The candidate source's usage terms are unverified, so the data coverage,
  quality, and date-conversion failures are still unknown.
- The official task instructions I found do not specify a COVID cutoff.
- A before/after comparison would describe an association only; it would not
  establish that COVID caused any change.
- Any future conclusions will depend on the actual CSV's coverage and on how
  failed date parses and missing values are handled.

## Submission tracking

- [ ] Real CSV obtained from an approved source and source URL/terms recorded
- [ ] Source usage permission confirmed
- [ ] CSV headers inspected and rate fields mapped
- [ ] Notebook runs end to end from a fresh kernel
- [ ] Written observation after every chart (mine)
- [ ] Pre/post cutoff confirmed and labelled
- [ ] Screenshots / outputs saved as required
- [ ] Demo video recorded (title card: full name, Data Science track, task title)
- [ ] LinkedIn post published with tag + `#oasisinfobyte`
