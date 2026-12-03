# Human-in-the-Loop Pairwise Labeling Pipeline & Cost Model

**What this is:** A full annotation pipeline specification and budget model for pairwise preference labeling (DPO / reward-model training) on a community college student-services AI assistant.

**Pipeline & Cost Highlights:**
* **Volume & Staffing:** Designed for 4,000 items (3,800 real pairs + 200 hidden gold-check items at 5%) using a small trained team (4 labelers + 1 adjudicator) on a self-hosted open-source tool (such as Label Studio) rather than an anonymous crowd marketplace.
* **Annotation Guidelines (`v1.0`):** Prioritizes factual accuracy against the official policy passage ("the student test") ahead of tone or length, with 13 explicit edge-case rules and 4 structured `Cannot Judge` reason codes (`R1`–`R4`).
* **7 Quality Checkpoints (`Q1`–`Q7`):** Includes a 100-item pre-launch pilot gate ($\ge 75\%$ agreement, Fleiss' $\kappa \ge 0.50$), daily hidden gold checks ($\ge 85\%$ accuracy), 25% blind overlap (1,000 items), weekly 50-item adjudicator audits, automated position-bias monitors, and a 100-item pre-release check.
* **Budget & Sensitivity Analysis:** Base spreadsheet estimate of $6,533 ($1.63/item across ~3.0 weeks), expanding to ~$7,800 all-in (~$2.00/item) after accounting for paid training, pilot labeling, tool setup, and adjudicator audits.

**Desk Check & Honest Limits:**
* Ran a 12-item desk check against the first draft of the rules: only 3 of 12 passed cleanly on draft one, while 9 of 12 exposed guideline gaps that were resolved in `v1.0`.
* Documented key limitations upfront: timings (2.5 min/item), agreement rates, and the 10% adjudication rate are unmeasured planning estimates, and the 12-item desk check was written by the guideline author rather than independent raters.
