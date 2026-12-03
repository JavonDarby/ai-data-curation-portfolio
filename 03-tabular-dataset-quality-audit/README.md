# Tabular Dataset Quality Audit (Titanic Manifest)

**What this is:** A Python quality and equity audit across all 891 rows and 15 columns of the Seaborn Titanic passenger dataset, supplemented by a 15-row random spot check and a full review of all 15 zero-fare rows.

**Key Findings & Failure Reporting:**
* **Missingness:** `deck` is 77.2% missing (688 rows), while `age` is 19.9% missing (177 rows)—the gap most likely to skew demographic or child-priority analysis.
* **Uniqueness & Validity:** Stripped passenger IDs cause 107 rows (12.01%) to appear as exact duplicates, while 15 rows show `fare = 0.00` (likely non-paying crew or line employees rather than typos).
* **Representation:** Seniors aged 66+ account for only 8 rows (0.9%), making elderly survival predictions unreliable.
* **Notebook Bug Caught:** Step 6's string consistency check silently evaluated zero columns because `pandas 3.0.2` stores text as `StringDtype` (`'str'`) rather than `'object'`. I caught the bug, ran the check manually, and documented the fix.
