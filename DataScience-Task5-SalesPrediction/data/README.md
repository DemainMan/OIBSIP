# Task 5 data folder — Advertising.csv

## Dataset

I use the classic `Advertising.csv` supplied by the authors of *An Introduction to Statistical Learning*.

- **Official resource page:** https://www.statlearning.com/resources-first-edition
- **Direct file:** https://www.statlearning.com/s/Advertising.csv
- **Local path:** `DataScience-Task5-SalesPrediction/data/Advertising.csv`

The CSV has **200 data rows** and five columns: an unnamed first column, `TV`, `radio`, `newspaper`, and `sales`. The unnamed column contains the sequence 1–200. My notebook verifies it is a row index and excludes it from modelling. The analysis uses `TV`, `radio`, `newspaper`, and `sales`.

## Local verification

I downloaded the CSV into this local folder and checked that it is a CSV text file. Its header contains the expected columns, and it has 201 lines total: one header line and 200 data rows. I also ran the Task 5 notebook from a fresh kernel in my project `.venv`; it read the file from the expected path.

## Usage and review note

The official resource page links to the CSV, but I did not find a separate licence statement for the CSV on that page. I will keep the raw CSV out of the public repository until I have reviewed the applicable data-use terms or obtained permission.

## Status

- [x] I downloaded the CSV from the official source into this local folder
- [x] I checked the file and confirmed its header and row count
- [x] The fresh Task 5 notebook run read this local file successfully
- [ ] I reviewed the applicable data-use terms before considering whether to commit the raw CSV