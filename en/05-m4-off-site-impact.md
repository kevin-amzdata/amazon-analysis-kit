# Module 4: Off-Amazon ads (counted with the "Off-Amazon Attribution Recovery Model DEMO")

> **Written for Claude to follow, and for people to understand.** Follow `01-core-rules.md`; terms are in `glossary.md`.
> **When to use:** the user wants to know what off-Amazon ads (Facebook, Google, YouTube, TikTok and the like) brought to Amazon.
> **Method:** off-Amazon ads are counted with the public "[Off-Amazon Attribution Recovery Model DEMO](https://github.com/kevin-amzdata/off-amazon-attribution-recovery-model-demo)". The result sits next to the four-part revenue split (module 1 section 12) in its own table. It is never added into the four parts.
> **How to read:** each section opens with one sentence; most then give an example, followed by the rules. Boxes titled "Details for Claude" can be skipped by people. Claude must follow them.

---

## 1. What the DEMO counts

**One sentence:** units bought on Amazon within 14 days after someone clicked an off-Amazon ad. The formula is "clicks that reached Amazon × the benchmark for that kind of ad".

**Example:** a search ad links straight to Amazon and gets 1,000 clicks. The benchmark for search ads linking straight to Amazon is "about 3.61 units per 100 clicks to Amazon", so the DEMO estimates 36.1 units.

**Rules:**
- **Counted:** the advertised products, plus other products from the same brand bought along with them. Metrics are calculated the way Amazon's ad reports do it, but with one 14-day attribution window.
- **Not counted:** people who would have bought anyway are not taken out. So this number is not the "extra" sales the ads created, and it can't be added to the four revenue parts.
- **Market totals only:** one row per market, no per-campaign numbers.

**Why the DEMO:**
- Tested at scale on simulated shops, with the scores published.
- Works for any brand.
- Calculates metrics the way Amazon's ad reports do, but with one 14-day attribution window.

---

## 2. Accuracy: 4 in 10 right on a simulated test

**One sentence:** the DEMO gets the rough size, but it isn't accurate enough to make budget calls on its own.

**What "right" means:** the estimate lands within 25% above or below the true answer. If the true answer is 100 units, an estimate from 75 to 125 counts as right.

**Test scores:**
- The test is 1,500 simulated shops with 3,480 questions. One question is one market of one shop, and each has a known answer.
- Taking Amazon's own number as is gets 2 in 10 right; the DEMO gets 4.
- So far it has been tested only on simulated data. There is no check against a real ad account yet.
- The DEMO is a very early, simplified version. The full model is not public; it gets 7 to 8 in 10 right on the same test.

**The report always includes this accuracy note,** in plain words, next to the off-Amazon numbers.

---

## 3. How to run it

**One sentence:** this repository doesn't contain the DEMO's files. Download them from the DEMO's repository, put them in the same Project as your off-Amazon data, and ask Claude to run it following the DEMO's README.

**Steps:**
1. Open the [DEMO repository](https://github.com/kevin-amzdata/off-amazon-attribution-recovery-model-demo), click the green "Code" button → "Download ZIP", and unzip it.
2. Upload `demo.py`, `rates_demo.csv` and the DEMO's README (`README.en.md` in English, `README.md` in Chinese) to the same Project that holds these rule files.
3. Prepare two tables: `campaigns.csv` (one row per campaign) and `daily.csv` (one row per campaign per day). Columns as in the DEMO's README. You can also upload your off-Amazon ad reports (C1 in `09-report-checklist.md`; add C2 for campaigns that go to your own site first) and ask Claude to turn them into these two tables following the DEMO's README.
4. If you have the average selling price per unit, add `prices.csv`. The DEMO then also gives sales, ROAS and ACOS.
5. Tell Claude: "Please run demo.py following the Off-Amazon Attribution Recovery Model DEMO README."

**Ask the user at Stop 1 (only they know):**
- Which off-Amazon campaigns ran, and in which market each one ran.
- Whether each campaign links straight to Amazon, or goes to your own site first, where a button sends people to Amazon.
- For campaigns that go to your own site first: how many times the "Go to Amazon" button was clicked, and where that number can be found.
- The currency of the spend.

**Details for Claude:**
- Run the DEMO as it is. Don't change its benchmarks or its formula.
- Fill in ad category (category), landing (landing) and clicks to Amazon (amazon_clicks) as the DEMO's README says. List how each campaign was classified under "Decisions I made for you".
- If the user gives no average selling price, you may calculate it from Business Reports for the same market and period (sales ÷ units). Say which report and which dates. Spend and price must be in the same currency.
- If a campaign that goes to the user's own site first has no button-click count, offer options under core rules section 10 (what to do when the rules don't cover a case) and let the user choose.

---

## 4. Putting the result next to the four revenue parts

**One sentence:** one table for the four revenue parts, a separate table for off-Amazon ads next to it. The numbers in the two tables are never added or subtracted.

**Example (made-up numbers):** one market, 30 days.

The four revenue parts (module 1 section 12), adding up exactly to total revenue:

| Part | Amount |
|---|---|
| Baseline | 550,000 |
| On-Amazon ads, direct | 200,000 |
| External events, direct | 60,000 |
| Unallocated | 190,000 |
| Total revenue | 1,000,000 |

Off-Amazon ads (DEMO estimate), shown on their own:

| Campaign | Clicks to Amazon | Estimated units |
|---|---|---|
| Google search ad, links straight to Amazon | 21,000 | 758.1 |
| Facebook social ad, goes to own site, then a button | 4,500 | 218.7 |
| Market total | 25,500 | 976.8 |

Average price per unit 100, estimated sales 97,680. Off-Amazon spend 51,000, ROAS 1.92, ACOS 52.2%.

Under the table, write three sentences:
1. This is the DEMO's estimate of "units bought on Amazon within 14 days after an off-Amazon ad click (including other products from the same brand)".
2. It includes people who would have bought anyway, so it can't be added to the four revenue parts.
3. The accuracy note (section 2).

**Rules:**
- Never move money from unallocated to off-Amazon ads, and never use the off-Amazon number to change the four parts.
- Labels: clicks and spend are measured; estimated units, sales and ROAS are labeled "external", source "Off-Amazon Attribution Recovery Model DEMO", low confidence.
- The DEMO gives one number, no range. Don't make up a range. Attach the accuracy note from section 2 instead (an exception to core rules 5.3).

**Details for Claude:** the DEMO's benchmarks are outside numbers, but they are used only in this separate off-Amazon table. They never enter the four parts and never fill any gap (an exception to core rules 5.6).

---

## 5. How to read it

**One sentence:** the DEMO number answers "how much did people brought by off-Amazon ads buy on Amazon", not "how much less would we sell without off-Amazon ads".

**Rules:**
- Off-Amazon ROAS is calculated the way Amazon's ad reports do it, but with one 14-day attribution window, and the DEMO is only a rough estimate. Don't use it to conclude whether off-Amazon or on-Amazon ads pay off better.
- Off-Amazon ads are not one of the four revenue parts. So orders from people who clicked an off-Amazon ad, organic orders that off-Amazon ads set off, and people who saw an ad and came back on their own all land in "unallocated". Never use the DEMO number to explain, offset or split unallocated.
- When giving a break-even margin, follow core rules section 7. Say that the sales in it are the DEMO's estimate and include people who would have bought anyway, so the margin really needed to break even may be higher.
- It gets 4 in 10 right on a simulated test. Good for the rough size and for which markets are roughly higher or lower. Not good enough on its own for scaling up, cutting or stopping.
- Markets or periods with a structural flag (Buy Box, stockout, new product): calculate and list them, but no efficiency conclusion (core rules section 6).

---

## 6. What to hand over

1. **Off-Amazon table:** one row per market: clicks, clicks to Amazon, spend, CPC, estimated units; with prices, also estimated sales, ROAS and ACOS. The three sentences from section 4 under it.
2. **How each campaign was classified:** ad category, landing, and where clicks to Amazon came from.
3. **The page that puts it next to the four revenue parts:** as in the section 4 example.
4. **Data request list:** e.g. button clicks missing for campaigns that go to the user's site first, or a missing average selling price.
