# Project Summary: Simulated Houston 311 Data, Cleaned and Documented
**Prepared by:** Javon Darby | **ITAI 3375 Final Project** | November 28, 2026

---

## What This Dataset Is
Houston 311 is the city's non-emergency line. People use it to report things like potholes, missed trash pickup, and water leaks. Data like this is messy. It has repeat rows, labels written five different ways, missing council districts, and tickets that look like they were closed before they were opened.

My dataset is a cleaned version of **simulated** 311 requests for July to September 2026. The records are modeled on how real Houston 311 data looks, but they are not real requests. I started with 5,045 raw rows and ended with **5,000 unique requests**. The package also has the Python notebook that did the work, a data sheet, a validation record, and a governance plan.

---

## Who Would Use It and What It Helps Decide
* **Students and analysts** practicing how to measure service performance, such as which kinds of requests miss their deadline most often.
* **Anyone learning data curation** who wants to see every cleaning step and every problem written down.

A city manager comparing districts is the kind of decision this is built to practice. Because the data is simulated, it should not be used to make real decisions about Houston.

---

## What I Checked and What I Found
* **Data quality.** I read through a random sample of 100 raw records one by one. 18 had at least one problem (mostly district formatting or blank districts), and my cleaning handled all of them correctly (0 mistakes in the 100). For the full file, 4,391 of 5,000 rows (87.8%) passed every check. 551 rows (11.0%) were missing a council district and 58 rows (1.2%) had missing or impossible close dates. I did not delete these rows. Each one has a `quality_flag`. Final checks on the saved file all passed: no duplicate IDs, and every row traces back to the raw file.
* **Patterns in the simulated data.** Of 4,154 closed tickets with good timestamps, 27.8% missed their deadline. Streets & Traffic missed most often (31.5%), then Code Enforcement & Neighborhoods (30.5%). District H (34.9%) and District I (33.1%) had higher miss rates than District E (21.6%) and District A (22.8%). Each district has only about 330 closed tickets, so only the two ends are clearly different. These patterns describe the simulated file, not the real city.

---

## What to Be Careful About
* **The data is simulated.** The city's real public 311 archive stops at April 2024, so this file could not have come from it.
* **ZIP codes are unreliable.** Every ZIP shows up in 9 to 11 different districts, which cannot happen with real ZIP codes. I tried using ZIP to fill in missing districts and it failed (15.9% correct, versus about 9.1% by guessing).
* **No text descriptions.** Request category is just a lookup of request type, so this is not a realistic dataset for training a ticket-routing model.
* **Small review sample.** I read 100 rows by hand, which is only 2% of the data. The rest was checked by code.
* **Open cases are left out of the miss rates,** so the real miss rates are probably higher. 380 tickets from July and August are still open in this data.

---

## What I Would Do Differently With More Time
1. **Use real data.** I would pull a real quarter from the City's open data portal, keep a log of the query, and run the same pipeline. Then the findings would mean something about Houston.
2. **Fix missing districts with official boundaries.** A map join against official district boundaries would be better than guessing from ZIP or neighborhood. A first step would be filling 531 of the 556 missing districts from super neighborhood once the boundaries confirm it.
3. **Review more rows by hand.** I read 100. With more time I would read several hundred, split across categories and districts.
4. **Add text descriptions and scrub them for personal information,** so the data could be used to train a text classifier.
5. **Cover more time.** One quarter cannot show seasonal swings like storms or freezes. I would extend it to two years.
