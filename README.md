# Amazon Analysis Kit for Claude

> **December 2026 update:** the off-Amazon module now uses the "[Off-Amazon Attribution Recovery Model DEMO](https://github.com/kevin-amzdata/off-amazon-attribution-recovery-model-demo)"; the revenue split now has four parts and no longer allocates indirect effects.

A set of rules that turns a Claude Project into a careful Amazon data analyst. You upload your own reports; Claude works out why revenue changed, what your on-Amazon ads really brought, and what to do next.

[繁體中文說明](README.zh-TW.md)

---

## What it helps you do

- **Why revenue changed:** each product split into traffic, conversion, order value and Buy Box, to find which product and which factor moved.
- **Where each dollar came from:** total revenue split into four parts: baseline, on-Amazon ads direct, external events direct, unallocated.
- **What on-Amazon ads really brought:** people who would have bought anyway taken out, then a 12-item check of the good and the bad, down to which campaign or search term to change.
- **Buy Box, stock, new products:** these structural problems are checked first, so supply problems aren't blamed on ads.
- **The next 13 weeks:** a baseline, a few possible paths, and a decision tree.
- **Off-Amazon ads:** counted separately with the "Off-Amazon Attribution Recovery Model DEMO" and shown on their own next to the four parts (see below).

---

## For practitioners: what's different

- **Revenue is split into four parts that must add up to the cent.** Baseline, on-Amazon ads direct, external events direct, unallocated. There is no reliable way yet to split organic orders set off by ads across the ads, so all of it stays in unallocated, and the kit says so.
- **No channel weights.** The "Google traffic counts 3× for ranking" type of claim has no traceable source, and the kit explains why.
- **Every number comes from code, with a most likely value, a 90% range and a label** (measured, derived, external, assumption, user decision). "Can't be calculated" is not an allowed answer.
- **A list of popular claims with no reliable source,** checked against papers, patents and official docs, so Claude never uses them to fill gaps.
- **No margin data, no "cut" or "scale up" advice.** Claude gives the break-even margin instead.

The files are written in plain language on purpose. The technical detail Claude needs sits in boxes marked "Details for Claude".

---

## Off-Amazon ads: the "Off-Amazon Attribution Recovery Model DEMO"

**What it counts:** units bought on Amazon within 14 days after someone clicked an off-Amazon ad (including other products from the same brand). It calculates metrics the way Amazon's ad reports do, but with one 14-day attribution window. It includes people who would have bought anyway, so it is shown on its own next to the four revenue parts, never added into them.

**Why it:**
- Tested at scale on simulated shops, with the scores published.
- Works for any brand.
- Calculates metrics the way Amazon's ad reports do, but with one 14-day attribution window.

**Accuracy:** "right" means the estimate lands within 25% above or below the true answer; if the true answer is 100 units, 75 to 125 counts as right. On the same simulated test (1,500 simulated shops, 3,480 questions, each with a known answer), taking Amazon's own number as is gets 2 in 10 right and the DEMO gets 5. One question is one market of one shop. The DEMO is a simplified version; the full model is not public and gets 7 to 8 in 10 right on the same test. So far everything has been tested only on simulated data, with no check against a real ad account yet.

**How to use it:** this repository doesn't contain the DEMO's files. Download them from the [DEMO repository](https://github.com/kevin-amzdata/off-amazon-attribution-recovery-model-demo), upload `demo.py`, `rates_demo.csv`, its README, and your own `campaigns.csv`, `daily.csv` and `attribution.csv` (units recorded by Amazon Attribution) to the same Project, then ask Claude to run it following the DEMO's README. Step by step in `05-m4-off-site-impact.md` section 3.

---

## What you get

A full analysis runs in four stops. Claude stops after each one and waits for you.

1. **Fact check:** Claude reads your reports, lists what it found (stockouts, Buy Box loss, promotions), and asks only what reports can't show.
2. **Plan:** what it will calculate, which methods, which periods it compares against.
3. **Results:** the main numbers with ranges, and what passed or failed the checks.
4. **Deep dive and report:** findings broken down to "who does what", good news and bad, then a final report.

At every stop Claude tells you what it did, what it decided for you, and what errors it fixed. At the end you get a downloadable analysis log, so every number can be traced and rebuilt.

---

## Quick start

1. Create a Claude Project.
2. Upload `01` to `09` from **one** language folder (`en/` or `zh-TW/`), plus `glossary.md`.
3. Paste the instructions block from `00-project-instructions.md` into the Project's instructions.
4. If you run off-Amazon ads, also upload the DEMO's files to the same Project (see "Off-Amazon ads" above).

Then upload your reports and type:
`Start analysis: US, Sept 1–30, why was revenue lower than in August?`

Not sure which reports to pull? See `09-report-checklist.md`.

---

## What's in the box

| File | What it is |
|---|---|
| `00-project-instructions.md` | Setup steps and the block to paste into the Project |
| `01-core-rules.md` | Rules for every analysis |
| `02` to `06` | Modules: revenue change and the four-part split, on-Amazon ads, Buy Box / stock / new products, off-Amazon ads (with the DEMO), next 13 weeks |
| `07-deep-dive-and-report.md` | Stop 4 and the final report |
| `08-external-evidence.md` | Outside numbers already checked, and claims with no reliable source |
| `09-report-checklist.md` | Which reports to pull, plus a safe way to let Claude set them up in your browser |
| `glossary.md` | Every term in English and Traditional Chinese |

English and Traditional Chinese versions say the same thing, section for section.

---

## Before you start

- **Amazon only.** Your own website, Walmart and retail stores are out of scope.
- **Code execution must be on.** Claude computes every number in code.
- **It uses a lot of your plan.** In testing, Stop 1 alone took a few minutes. Analyze one market and one question at a time.
- **You pull the reports yourself.** The kit tells you which ones. It never asks for passwords or logs in for you.
- **Why Claude:** in my own use, Claude handled this kind of strict, multi-step analysis better than other assistants. The rules are plain text, so you can try them elsewhere, but they were built and tested on Claude.
- **Estimates, not guarantees.** Every number comes with a range and a confidence label. Decisions are yours.

Not affiliated with Amazon or Anthropic.

---

## Author

Kevin Cheng, Amazon e-commerce data analyst.
- LinkedIn: [kevin-amzdata](https://www.linkedin.com/in/kevin-amzdata)
- X: [@kevin_amzdata](https://x.com/kevin_amzdata)
- Threads: [@kevin.amzdata](https://www.threads.com/@kevin.amzdata)

---

## License

[CC BY 4.0](LICENSE). Use it, change it, use it commercially. Just credit the source and say what you changed.
