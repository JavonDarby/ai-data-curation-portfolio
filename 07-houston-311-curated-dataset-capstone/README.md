# ITAI 3375 Final Project: Simulated Houston 311 Service Requests (Q3 2026)
**Student:** Javon Darby | **Course:** ITAI 3375, Curating Data for AI Optimization | **Instructor:** Professor Anna Devarakonda | **Date:** November 28, 2026

**The records in this project are simulated.** They are modeled on the City of Houston's public 311 data but are not real service requests.

## What is in this ZIP
* `data/houston_311_sim_curated_2026Q3.csv`: the curated dataset (5,000 unique records, 16 columns, case IDs for traceability, and a quality flag on every row).
* `data/houston_311_sim_raw_2026Q3.csv`: the raw simulated file (5,045 rows) with the four coordinate columns removed.
* `data/validation_sample_100.csv`: the 100-record random sample with raw values, curated values, and rule checks.
* `data/validation_sample_100_reviewed.csv`: the same 100 records with my review note on every row.
* `notebook/01_houston_311_curation_pipeline.ipynb`: the notebook that makes the curated file. Run it top to bottom. It also records what failed.
* `documentation/01_Data_Sheet.md`: the data sheet.
* `documentation/02_Validation_Record.md`: counts and evidence for what I checked.
* `documentation/03_Governance_Plan.md`: regulations, roles, checkpoints, incident steps, and open gaps.
* `documentation/04_Project_Summary_Writeup.md`: a plain-language summary.
* `CHANGELOG.md`: version history and incident log.

## How to run the notebook
Needs Python 3 with `pandas`, `numpy`, and `scipy`. Open the notebook from the `notebook/` folder and run all cells. It reads the raw file from `../data/` and rewrites the curated file and the sample file.
