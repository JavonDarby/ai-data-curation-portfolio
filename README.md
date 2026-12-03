# AI Data Curation & Dataset Engineering Portfolio

**Javon Darby** | Undergraduate Junior, AI & Robotics (Houston Community College)  
**GitHub:** [github.com/JavonDarby](https://github.com/JavonDarby) | **LinkedIn:** [linkedin.com/in/javon-darby](https://linkedin.com/in/javon-darby)

## What This Repository Is
This portfolio collects seven end-to-end data curation, auditing, and governance projects I completed between August and December 2026. Rather than dumping raw homework scripts into a folder, each directory documents a specific decision in the data lifecycle—how raw records were sampled, audited for missingness and representation bias, checked against regulatory and licensing rules, and packaged so another engineer can actually trust the data.

---

## Where to Start (Repository Guide)

| Folder | Focus Area | Summary & Key Metrics |
| :--- | :--- | :--- |
| **[01-ai-market-and-role-analysis](./01-ai-market-and-role-analysis)** | Industry & Skill Mapping | Evaluated $n=22$ job postings across healthcare, aerospace, semiconductors, generative AI, and biomedical publishing; filtered out $n=11$ mislabeled or ghost listings and mapped required skills across 5 verified roles. |
| **[02-medical-device-recall-datasheet](./02-medical-device-recall-datasheet)** | Dataset Documentation | Built a full Datasheet for the FDA `openFDA` Device Recall API (`device/recall.json`), verifying live metadata (`product_code:FOZ`, $n=394$ records) and documenting non-random status freezes and downstream clinical risks. |
| **[03-tabular-dataset-quality-audit](./03-tabular-dataset-quality-audit)** | Automated & Manual Quality Auditing | Audited all 891 rows and 15 columns of the Seaborn Titanic dataset across completeness, uniqueness (107 apparent duplicate rows caused by stripped IDs), validity (15 zero-fare rows), and subgroup representation. |
| **[04-college-majors-curation-pilot](./04-college-majors-curation-pilot)** | Lifecycle Plan & Pilot Pipeline | Audited FiveThirtyEight's `recent-grads.csv` (173 majors, 6,771,654 people) for community college transfer advising; hand-read a random sample of 30 rows (finding 4 problem rows) and flagged 35 of 173 rows as not advice-ready without deleting small programs. |
| **[05-labeling-pipeline-design-and-cost-model](./05-labeling-pipeline-design-and-cost-model)** | Human-in-the-Loop Annotation | Designed a 4,000-item pairwise preference labeling pipeline (4 labelers + 1 adjudicator, 7 QA checkpoints, 13 edge-case rules), stress-tested with a 12-item desk check (9 of 12 exposed draft gaps), and modeled a $6,533 base / ~$7,800 all-in budget. |
| **[06-healthcare-ai-governance-plan](./06-healthcare-ai-governance-plan)** | Regulatory & Compliance Governance | Designed an 8-policy, 8-checkpoint governance framework for a hypothetical hospital readmission model (`ReAdmit-30`, 18,000 adult patients) mapped to HIPAA, ACA Section 1557, Texas HB 149 (TRAIGA), and Texas SB 1188. |
| **[07-houston-311-curated-dataset-capstone](./07-houston-311-curated-dataset-capstone)** | End-to-End Curated Dataset Capstone | Full curation pipeline, reproducible Python notebook, Datasheet, Validation Record ($n=100$ reviewed sample), Governance Plan, and executive summary for Houston 311 Service Requests. |

---

## Term Reflection: What Was Hard & What I Would Do Differently

### What I Learned
The biggest shift in how I think about data came from realizing that clean-looking numbers are often the most dangerous. On my midterm pilot (`recent-grads.csv`), 5 of the top 10 highest-paying majors in the raw ranking had fewer than 30 survey respondents, and the smallest sample tier ($n < 10$) actually showed the narrowest interquartile spread ($0.306$ vs. $0.544$ for larger samples)—meaning the published quartiles looked most certain right where the sample was weakest. Similarly, when documenting the FDA device recall endpoint, reading the fine print showed that `recall_status` freezes after classification, which would break any live clinical alert system built on top of it.

### What Was Difficult & What Failed
* **Tooling and Environment Bugs:** While building the `openFDA` Datasheet, my fetch tool cached the first query (`product_code:FOZ`, 394 records) across every subsequent API call, preventing me from pulling the unfiltered dataset row count. In the tabular quality audit notebook, the built-in string consistency loop silently checked zero columns because `pandas 3.0.2` uses `StringDtype` (`'str'`) instead of `'object'`. Calling those failures out directly instead of hiding them taught me to always verify what a script actually executed.
* **Wrong Initial Assumptions:** During the midterm audit, I wrote two automated consistency rules (`Full_time + Part_time = Employed` and job-type sums $\le$ `Employed`) expecting a handful of bad rows. Instead, 172 of 173 rows and 85 of 173 rows failed them because the underlying Census definitions overlap. Hand-reading 30 random rows also caught a 1.75x interquartile spread in Pharmacy that passed every automated rule, forcing me to add a new spread rule (`R10`).
* **Writing Unambiguous Annotation Rules:** When designing the pairwise preference labeling pipeline, 9 of 12 boundary test cases failed my first draft of the guidelines (such as distinguishing true crisis cues from student exaggeration or handling friendly vs. formal tone). Stress-testing edge cases before hiring labelers prevented silent disagreement later.
* **Translating Legal Rules into Engineering Checks:** In the healthcare governance plan, mapping state and federal rules (HIPAA, Section 1557, Texas TRAIGA, SB 1188) showed how many real compliance decisions—like setting a 5-percentage-point subgroup recall gap or a 0.2 drift threshold—are engineering judgment calls rather than numbers written into a statute.

### What I Would Do Differently Next Time
1. **Hand-Read Raw Rows Before Writing Rules:** In early projects, I wrote automated validation checks first and only sampled rows afterward. Hand-reading 30 to 100 rows upfront (as I did in my Houston 311 capstone) catches structural quirks and definition mismatches before I waste time coding false-positive error flags.
2. **Enforce Schema and Type Assertions at Ingestion:** After getting burned by silent `StringDtype` filtering and API pagination/caching limits, I would start every pipeline with explicit schema, row-count, and SHA-256 hash checks right at ingestion.
3. **Separate Containment from Investigation in Small-Team Governance:** In my healthcare governance plan, I assigned both incident containment and investigation to the Security Officer. On a real deployment, I would split those roles or define an external escalation path so one person isn't auditing their own response under time pressure.
