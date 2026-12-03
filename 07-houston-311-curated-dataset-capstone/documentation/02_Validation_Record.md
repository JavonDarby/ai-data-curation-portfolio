# Validation & Evidence Record
**Dataset:** Simulated Houston 311 Service Requests (Q3 2026) | **Author:** Javon Darby | **Date:** November 28, 2026

This record uses counts instead of general statements. All numbers come from the notebook. **All findings describe the simulated dataset only, not the real City of Houston.**

---

## 1. Sample Audit (100 records, reviewed row by row)
I drew a random sample of **100 deduplicated raw records** (`random_state=42`, notebook Section 6). I went through all 100 rows, comparing the raw values to the curated values for each case ID, and wrote a note on every row in `data/validation_sample_100_reviewed.csv`. The notebook's rule checks (`data/validation_sample_100.csv`, which has the raw values, curated values, and one column per rule) gave the same counts.
* **Records reviewed:** 100 (79 Closed, 17 Open or In Progress, 4 Cancelled)
* **Raw records with at least one problem:** **18 (18%)**. 17 rows had one problem and 1 row had two, for 19 problems in total:
  * 8 had a `"District "` prefix on the district
  * 6 had a blank district
  * 4 had a request type with extra spaces or odd capitalization
  * 1 was Closed with no close date
  * 0 had a close date before the created date
* **Curation mistakes found:** **0 of 100.** For every row I checked that the cleaned request type matches the raw one, the district prefix was stripped or the blank became `UNKNOWN`, the quality flag matches the problem, and open or cancelled rows are marked `OPEN_OR_CANCELLED`.
* **Something I noticed that the rules do not catch:** 11 of the 17 Open or In Progress rows were created before September 1, so in this data they have been open for months. I kept them as given (see Section 6).
* **How much to trust it:** with only 100 rows, an 18% rate could really be anywhere from about 12% to 27%. The full-file counts in Section 2 are the better numbers.

---

## 2. Full-File Counts (5,045 raw rows to 5,000 curated)
| Check | Raw rows | Curated rows | What I did |
| :--- | :---: | :---: | :--- |
| Total records | 5,045 | 5,000 | Removed 45 exact duplicates. |
| Clean (`VALID`) | n/a | 4,391 (87.8%) | Fine for all SLA and category work. |
| Missing district | 564 | 551 (11.0%)* | Set to `UNKNOWN`, kept. |
| Closed, no close date | 37 | 36 (0.7%) | Flagged, left out of duration math. |
| Close date before created date | 23 | 22 (0.4%) | Flagged, left out of duration math. |
| Open / In Progress / Cancelled | 793 | 788 (15.8%) | Kept, marked `OPEN_OR_CANCELLED`. |

*Raw counts include the duplicate rows.*
*\*556 rows in total have `council_district = UNKNOWN`. 5 of them also had a timestamp error and got the timestamp flag instead.*

**Final checks on the saved curated CSV (notebook Section 8):**
* 5,000 rows and 5,000 unique `source_case_id` values
* 0 case IDs that are missing from the raw file (every row traces back)
* 0 rows with a missing request type or category
* 0 ZIP codes that are not 5 digits
* 0 rows with a due date on or before the created date
* 0 rows created outside July 1 to September 30, 2026
* 0 negative resolution times
* 0 rows marked MISSED_SLA that were actually closed before the due date

---

## 3. Coverage Across the Groups That Matter
### A. By request category
| Category | Rows | % | Closed with good timestamps | SLA miss rate | Median hours |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Solid Waste & Recycling | 1,638 | 32.8% | 1,357 | 26.7% | 57.6 |
| Streets & Traffic | 1,279 | 25.6% | 1,079 | 31.5% | 95.2 |
| Water & Wastewater | 1,091 | 21.8% | 889 | 23.8% | 27.2 |
| Code Enforcement & Neighborhoods | 702 | 14.0% | 586 | 30.5% | 194.8 |
| Parks & Public Spaces | 290 | 5.8% | 243 | 25.5% | 121.3 |
| **Total** | **5,000** | **100%** | **4,154** | **27.8%** | **72.4** |

Parks & Public Spaces has only 290 rows, so its numbers are less reliable than the others.

### B. By council district
Each district has about 320 to 370 closed tickets with good timestamps. The interval is a 95% Wilson confidence interval.

| District | Closed (n) | SLA miss rate | 95% interval | Median hours |
| :-: | :-: | :-: | :-: | :-: |
| H | 367 | 34.9% | 30.2 to 39.9 | 92.0 |
| I | 335 | 33.1% | 28.3 to 38.3 | 86.2 |
| B | 335 | 31.0% | 26.3 to 36.2 | 80.2 |
| D | 317 | 28.7% | 24.0 to 33.9 | 73.7 |
| G | 319 | 28.5% | 23.8 to 33.7 | 80.7 |
| J | 328 | 27.1% | 22.6 to 32.2 | 64.1 |
| C | 328 | 26.8% | 22.3 to 31.9 | 64.8 |
| F | 350 | 24.9% | 20.6 to 29.6 | 70.2 |
| K | 338 | 24.6% | 20.3 to 29.4 | 63.3 |
| A | 338 | 22.8% | 18.6 to 27.5 | 67.7 |
| E | 333 | 21.6% | 17.5 to 26.4 | 62.0 |
| UNKNOWN | 466 | 28.8% | 24.8 to 33.0 | 65.9 |

A chi-square test across districts A to K gives p = 0.0009, so the differences are not just chance. But neighbors in the ranking overlap a lot. Only the two ends (H and I versus E and A) are clearly different.

### C. By intake channel
| Channel | All rows | Closed (n) | SLA miss rate |
| :--- | :---: | :---: | :---: |
| Phone (311) | 2,621 | 2,178 | 28.8% |
| Mobile App | 1,399 | 1,172 | 27.0% |
| Web Portal | 770 | 640 | 26.1% |
| Email | 210 | 164 | 27.4% |

Email is the smallest group (164 closed), so be careful with it.

---

## 4. What My Filtering Removed and Who It Could Affect
* **What I removed:** 45 exact duplicate rows and 5 columns (the four coordinate columns and `OBJECTID`). No unique request was dropped.
* **Rows left out of timing math:** 788 open, in progress, or cancelled rows and 58 rows with bad timestamps. The SLA miss rates only use the 4,154 closed rows with good timestamps. Cases that are still open are probably the slowest ones, so the miss rates are likely **lower** than the true rates.
* **Missing districts:** 556 rows (11.1%) have no district. Leaving them out of a district comparison drops about 11% of requests, and they may not be missing at random.

---

## 5. Synthetic Content
* **The whole dataset is simulated.** The raw file was not pulled from the City of Houston. The city's public 311 archive covers 2011-11-10 to 2024-04-16, so it cannot contain Q3 2026 requests, and its fields do not match this file.
* **Rows added by my pipeline:** 0. Every derived column (`request_category`, `sla_target_hours`, `resolution_hours`, `sla_status`, `quality_flag`) is a rule-based calculation from the raw columns.
* **The generation script is not in the package,** so I cannot say exactly how the simulation made its messy values.

---

## 6. Problems I Found and Chose to Accept
1. **556 rows with no district (11.1%).** I tried filling them from ZIP code and it failed: the most common district for each ZIP matched only 15.9% of known rows, and random guessing would get about 9.1%. Every ZIP appears with 9 to 11 districts. I kept the rows as UNKNOWN.
2. **58 closed rows with bad timestamps (1.2%).** I kept them with a flag so total counts stay right, and left them out of timing math.
3. **`zip_code` is unreliable in all 5,000 rows.** I kept the column but warn against using it.
4. **I did not fill districts from super neighborhood.** 531 of the 556 UNKNOWN rows do have a super neighborhood, and all 30 named neighborhoods map to a single district in this file. I did not use this because the mapping would come from the same file, and real super neighborhoods can cross district lines. It would need official boundary data.
5. **Old open tickets.** 565 rows are Open or In Progress, and 380 of them were created before September 1, 2026. They are kept as given and counted as `OPEN_OR_CANCELLED`, so they never count as missed deadlines. This is one more reason the miss rates are probably too low.
