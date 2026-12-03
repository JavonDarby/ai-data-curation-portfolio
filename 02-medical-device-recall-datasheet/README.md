# Datasheet: openFDA Device Recall Database

**What this is:** A structured Datasheet for Datasets covering the U.S. FDA `openFDA` medical device recall endpoint (`api.fda.gov/device/recall.json`), written for a clinical engineering or hospital procurement team.

**What I did:**
* Documented provenance (21 CFR 806.10 enforcement reports entered into FDA's Recall Enterprise System), row grain (one filed recall event, not one physical unit), and nested `openfda` harmonization fields.
* Verified a live query (`product_code:FOZ` returning 394 records as of September 16, 2026) and documented a session fetch-caching failure that blocked pulling the unfiltered dataset total.
* Flagged critical downstream hazards: `recall_status` is frozen after classification and cannot be used to track live recall status or make real-time patient-care decisions.
