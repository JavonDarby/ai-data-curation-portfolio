# Curation Plan & Pilot: College Majors and Earnings

**What this is:** A lifecycle curation plan, Python pilot pipeline, and quality/governance audit for FiveThirtyEight's `recent-grads.csv` (173 college majors covering 6,771,654 people from the 2010–2012 ACS), built for a community college transfer advisor.

**Key Findings & Failure Reporting:**
* **Testing the Riskiest Assumption:** In the raw median-earnings ranking, 5 of the top 10 majors are based on fewer than 30 respondents (including Metallurgical Engineering with $n=3$ and Mining Engineering with $n=7$).
* **Hand-Read Sample ($n=30$):** Auditing 30 random rows exposed 4 problem rows (13.3%), including Pharmacy (`n=38`), where P25 ($20,000) and P75 ($90,000) had a 1.75x median spread despite passing every automated check.
* **Non-Destructive Curation:** Flagged 35 of 173 rows (20.2%) as `not advice-ready` while keeping all 173 rows visible so small programs like Library Science ($n=2$) are not silently erased.
