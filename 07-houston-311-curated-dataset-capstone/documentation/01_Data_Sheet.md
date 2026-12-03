# Data Sheet: Simulated Houston 311 Service Requests (Q3 2026)
**Author:** Javon Darby | **Course:** ITAI 3375, Curating Data for AI Optimization | **Version:** 1.0 | **Date:** November 28, 2026

> **The records in this dataset are simulated.** They are modeled on the City of Houston's public 311 data. They are not real service requests, and nothing in this dataset describes how the real City of Houston performed.

---

## 1. Motivation
* **Why was this dataset created?** I made it for the ITAI 3375 final project, to practice taking a messy service-request dataset and turning it into something another person could use. It is built to answer three questions from my Week 13 blueprint:
  1. Which request types and categories most often miss their service level agreement (SLA) deadline?
  2. Do resolution times and SLA miss rates differ across City Council Districts A to K?
  3. Can many detailed request types be grouped into a few clean categories? (Yes, 18 types map to 5 categories. See Section 5 for limits on using this for a classifier.)
* **Who made it and who paid for it?** I made it as a student at Houston Community College. No one funded it.

---

## 2. Composition
* **What does each row represent?** One simulated 311 service request created between July 1 and September 30, 2026.
* **How many rows?** **5,000 unique requests**, cleaned from 5,045 raw rows.
* **Columns (16):**
  * `source_case_id`: the case number from the raw file, kept so every row can be traced back to the raw data.
  * `request_category` (5 classes): Solid Waste & Recycling, Streets & Traffic, Water & Wastewater, Code Enforcement & Neighborhoods, Parks & Public Spaces.
  * `request_type` (18 classes): the cleaned request subtype. `request_category` is a direct lookup of this column.
  * `department`: Solid Waste Management, Houston Public Works, Department of Neighborhoods, or Parks and Recreation.
  * `intake_channel`: Phone (311), Mobile App, Web Portal, or Email.
  * `case_status`: Closed, Open, In Progress, or Cancelled.
  * `created_at`, `sla_due_at`, `closed_at`: timestamps (`closed_at` is blank for open or cancelled cases and for rows with a bad timestamp).
  * `sla_target_hours`, `resolution_hours`: the SLA window and the actual time to close, in hours.
  * `sla_status`: MET_SLA, MISSED_SLA, OPEN_OR_CANCELLED, or UNVERIFIABLE_TIMESTAMP.
  * `council_district`: A through K, or UNKNOWN.
  * `super_neighborhood`: Houston super neighborhood name, or UNKNOWN.
  * `zip_code`: 5-digit ZIP. **Do not use it for location analysis.** Every ZIP shows up with 9 to 11 different council districts, which is not possible for real ZIP codes.
  * `quality_flag`: VALID, MISSING_DISTRICT_FLAGGED, MISSING_CLOSED_DATE, or NEGATIVE_DURATION_ERROR.
* **Why this structure?** The real Houston 311 layer is built around mapping, with coordinates, long address fields, and free-text notes. My three questions are about timing and categories, so I built the columns around those: pre-computed hours, an SLA outcome, a 5-category label, and a quality flag on every row.
* **What is missing (stated openly):**
  * **Animal requests.** The real Houston 311 data leaves these out because they are filed in a separate system, and this dataset follows that.
  * **Location gaps.** 556 rows (11.1%) have no council district and 269 rows (5.4%) have no super neighborhood. The reason is not recorded.
  * **No free-text description, address, or caller information.** The real layer has these fields. This dataset does not.
  * **Reporting bias.** Real 311 data shows who reports problems, not where problems are worst. This dataset copies that structure, so the same caution applies.
  * **SLA clock rules.** I do not know whether the real city pauses SLA clocks on weekends or holidays. That information is unavailable, so I did not assume it.

---

## 3. Collection
* **How was the data gathered?** The records are simulated. The package does not include the script or prompt that produced them, so how the simulation was set up (including how the messy values were created) is not documented. I treated the raw file as given and curated it as is.
* **Check against the real source.** I looked at the City of Houston's public 311 archive layer (`mycity2.houstontx.gov/pubgis01/rest/services/311/311_ARCHIVED_CASES/MapServer`). It covers requests from 2011-11-10 to 2024-04-16 and has about 58 fields, including address and free-text description fields. A Q3 2026 extract with this 16-field layout could not have come from it, which is why I label this data as simulated.
* **Internal checks that agree with this** (notebook Section 7): case numbers have no relationship to creation time (correlation 0.004), and ZIP codes do not line up with council districts.
* **Consent and people:** No real person is in this dataset.

---

## 4. Processing (what I removed, changed, and kept)
Every step is in `notebook/01_houston_311_curation_pipeline.ipynb`.
1. **Duplicates removed (45 rows).** 45 rows were exact copies of another row (same `CASE_NUMBER` and same values in every column). I kept one of each. 5,045 raw rows became 5,000.
2. **Columns removed (5).** I took out `LATITUDE`, `LONGITUDE`, `X_COORD`, and `Y_COORD` from the raw file before packaging, and the pipeline drops `OBJECTID`. Since the data is simulated no real household is at risk, but I kept the privacy habit so the pipeline works the same way on real data.
3. **Request types cleaned (270 rows fixed).** I trimmed extra spaces and fixed capitalization (for example `"POTHOLE  "` and `"pothole"` both became `"Pothole"`). All 5,000 rows map to 18 request types and 5 categories.
4. **Districts cleaned (675 rows fixed, 556 flagged).** 675 rows had a `"District "` prefix, which I stripped to a single letter. 556 rows had no district. I labeled them UNKNOWN instead of deleting them, so total request counts stay correct.
5. **Bad timestamps flagged, not deleted (58 rows).** 36 Closed rows had no close date and 22 had a close date before the created date. I kept them, set `quality_flag`, and set `sla_status` to UNVERIFIABLE_TIMESTAMP so they stay out of timing math.

---

## 5. Uses
* **Good uses:**
  * Practicing SLA and response-time analysis by category and by council district.
  * Practicing a full data curation workflow: cleaning, flagging, validating, documenting.
  * A classification demo using tabular columns. `request_category` is a direct lookup of `request_type` and there is no free-text column, so a model that predicts category from type is trivial. It is **not** a realistic ticket-routing benchmark.
* **Not suitable for (at least these):**
  1. **Drawing conclusions about the real City of Houston.** The records are simulated, so miss rates and district differences do not describe real service.
  2. **Enforcement targeting or neighborhood risk scoring.** Even real 311 data shows who complains, not where conditions are worst, and using it this way would reinforce reporting bias.
  3. **ZIP-level or neighborhood-level location analysis.** `zip_code` does not agree with `council_district`, and 556 rows have no district.
  4. **Real-time dispatch or live monitoring.** It is a fixed historical snapshot.
  5. **Identifying real people or households.** There are none in it, and no one should try to link it to real people.

---

## 6. Distribution & Maintenance
* **License and terms:** Because the data is simulated, no City of Houston terms apply to the records. If it is ever replaced with real city data, the City's Open Data terms and attribution rules would apply (see the Governance Plan).
* **Files:** `data/houston_311_sim_curated_2026Q3.csv` (curated), `data/houston_311_sim_raw_2026Q3.csv` (raw, coordinates removed), `data/validation_sample_100.csv` and `data/validation_sample_100_reviewed.csv` (audit sample and review notes), and the notebook.
* **Contact and maintenance:** Javon Darby, ITAI 3375, Houston Community College. This is a frozen v1.0 snapshot. Changes are logged in `CHANGELOG.md`.
