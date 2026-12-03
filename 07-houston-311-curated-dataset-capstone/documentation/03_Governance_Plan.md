# Governance Plan
**Dataset:** Simulated Houston 311 Service Requests (Q3 2026) | **Author:** Javon Darby | **Framework:** ITAI 3375 Module 12 | **Date:** November 28, 2026

This dataset is simulated, so no real person's data is in it. I still wrote the plan as if the same pipeline were run on real 311 data, because that is how the dataset would actually be used. Where a rule only matters for real data, I say so.

---

## 1. Scope
* **Data:** 5,000 simulated service requests for Houston, Texas, July 1 to September 30, 2026.
* **People represented:** none. The rows imitate requests from residents and city staff, but no real person is in the file. There are no names, phone numbers, emails, addresses, or free-text fields.
* **Purpose:** coursework and portfolio practice with SLA analysis and data curation.

---

## 2. Which Rules Apply and Why
1. **Texas Public Information Act (Gov. Code Ch. 552).** *Applies only if real data is used.* Real 311 logs are public records. The file here is not a city record, so it does not apply today. *Control:* the package stays free of coordinates and free text, so a real version would not need extra redaction.
2. **Texas Data Privacy and Security Act (TDPSA).** *Unresolved.* I believe it mostly exempts government entities, but I have not confirmed how that applies to city data. It does not apply to this simulated file. See Section 6.
3. **HIPAA, FERPA, GLBA.** *Do not apply.* There is no health, student, or financial data.
4. **NIST AI Risk Management Framework.** *Applies as a guide.* People could use this data to train a model or compare districts, and missing districts (11.1%) and reporting bias could skew the results. *Controls:* the unsuitable-uses list in the Data Sheet and a `quality_flag` on every row.
5. **Misrepresentation risk.** There is no law for this, but it is the most likely real problem here. If someone cites these numbers as the real city's performance, they would be wrong. *Control:* the word "simulated" is in every document and in the file names.

---

## 3. Roles and Decision Rights
| Role | Who | What they can decide |
| :--- | :--- | :--- |
| **Data Steward** | Javon Darby | Cleaning rules, column design, category mapping, quality flags, documentation, and when a new version is released. Runs the incident response. |
| **Academic Reviewer** | Professor Anna Devarakonda, ITAI 3375 | Reviews the package before it is shared outside the course, can require fixes to the documentation, and has the final say on whether it is ready to publish. |
| **Real-data publisher (reference only)** | City of Houston 311 / GIS team | Owns the real 311 data this file imitates. They have not reviewed or approved this dataset, and they decide the terms for any real city data used later. |

**Users (not a decision-making role):** Anyone using the file may analyze it. They may not present it as real city data, try to identify people, use it to target enforcement, or republish it without the documentation.

---

## 4. Audit Checkpoints Across the Lifecycle
1. **Before building:** I compared the dataset against the City's real 311 archive layer. It ends at 2024-04-16 and has a different field list, so I labeled this data as simulated.
2. **During processing:** The notebook compares row counts (5,045 to 5,000), confirms the coordinate columns are not in the curated or the raw file, and checks that every curated `source_case_id` exists in the raw file (0 missing).
3. **At release:** The Data Sheet, Validation Record, and this plan go in the same ZIP as the CSV, so nobody gets the data without the warnings.
4. **During use:** Any public table made from this dataset must hide counts smaller than 10 per `zip_code` and `request_type` cell, and must say the data is simulated.
5. **End of life:** I plan to keep the original file that still has coordinates only until the end of May 2027, then delete it. The coordinate-free v1.0 package stays archived.

---

## 5. Incident Response (first hour)
This covers two problems: (a) real personal information is found in the data, or the file is badly corrupted, and (b) someone is using the data as if it were real.
* **Minutes 0 to 15, Contain:** Take down any shared link or repository copy and keep one local copy.
* **Minutes 15 to 30, Assess:** Run a pattern search on all 5,000 rows for names, phone numbers, and emails. Count affected rows and work out who has the file.
* **Minutes 30 to 45, Notify:** Tell Professor Devarakonda. If the problem is in real city data, send a notice to the City of Houston 311 Open Data contact. If someone is misusing the data, send them a correction.
* **Minutes 45 to 60, Fix and record:** Write the time found, the cause, the affected `source_case_id` values, and what I did in `CHANGELOG.md`. Fix the problem and release v1.1 only after the checks pass.

---

## 6. Gaps I Could Not Resolve
* **Generation method:** The script or prompt that created the simulated data is not in the package. I cannot say how the messy values were made, so I cannot explain why districts and ZIP codes disagree.
* **TDPSA:** I have not confirmed whether it applies to city-sourced data. I am not guessing.
* **Real-data redaction:** I do not know how the City removes personal information from its real 311 free-text fields. This matters only if real data replaces the simulated data.
* **SLA clock rules:** I do not know whether the real city pauses SLA clocks for holidays or weather. Treat misses of less than 4 hours with caution.
* **Single steward:** One person holds curation, release, and incident decisions. The only outside check is the instructor. A second reviewer is not set up.
