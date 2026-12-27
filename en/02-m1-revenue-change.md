# Module 1: Why revenue changed, and the four-part revenue split

> **Written for Claude to follow, and for people to understand.** Follow `01-core-rules.md`; terms are in `glossary.md`.
> **When to use:** the question is "why did sales go up or down", or "where did each dollar come from". Most analyses start here.
> **This module has two halves:** sections 1 to 11 only read reports and explain why the total changed; sections 12 to 18 split total revenue into four parts.
> **How to read:** each section opens with one sentence; most then give an example, followed by the rules.

---

## 1. What this module answers

**One sentence:** sections 1 to 11 answer "why did the total change". Sections 12 to 18 answer "where did each dollar come from".

**Fixed method:** break the change down with arithmetic first, then list candidate explanations. Never jump straight to a cause.

**Example:** the same drop in total revenue can hide three different problems:
- Product A lost 70% of its traffic: a traffic problem.
- Product B kept its traffic, but its conversion rate halved: a conversion problem.
- Product C fell with its whole category: a market problem.

Mixed together, all three are invisible.

---

## 2. What data you need

**One sentence:** Business Reports by child ASIN, plus the chosen comparison periods.

**Must have:**
- Business Reports by child ASIN, for the analysis period and the comparison periods, by week or by day. Fields: Sessions, Page Views, units, ordered product sales, Unit Session Percentage, Featured Offer (Buy Box) %.
- The comparison periods chosen under core rules section 9 (how to pick comparison periods).

**Nice to have:**
- The same data for the whole store, not only the products in scope. Used to tell "this product's problem" from "the whole store's problem".
- Ad reports (module 2). Used to see whether traffic changes line up with ad changes.
- Last year's same period.

**When data is missing:** say what's missing, add it to the data request list, and continue at a lower precision level.

---

## 3. Step 1: Classify the overall change

**One sentence:** look at total Sessions, units and conversion over the period, and put the change into one of four types.

| Type | Traffic | Units | Conversion | What it means |
|---|---|---|---|---|
| Hitting the ceiling | Enough or flat | Don't respond to more traffic | Slowly falling | Traffic isn't the problem. Conversion is the limit |
| Traffic collapse | Drops sharply | Drop with it | May even rise | The top of the funnel disappeared |
| Competitor erosion | Flat | Fall | Fall | People still come. Someone else converts them |
| Healthy growth | Rises | Rise | Rises | Real demand is growing |

**The key test:** do units respond to traffic? That separates "hitting the ceiling" from the other three.

**Example:** Sessions rose 30%, units rose only 2%, conversion slowly fell. This looks like hitting the ceiling: traffic is coming in, and conversion is where it's stuck. (Whether to change budget is written in Step 7 under the "business judgment" rules.)

---

## 4. Step 2: Break down every product (required)

**One sentence:** split each product's revenue change into four factors: traffic, conversion, average order value, Buy Box share.

**Example:** a product's Sessions fell from 10,000 to 8,000. Conversion, order value and Buy Box share didn't change. Revenue fell 20%, all of it from traffic. A traffic problem.

**Rules:**
- Do it for every product and every comparison.
- Four factors: traffic (Sessions) × conversion rate × average order value × Buy Box share.
- Use measured Business Reports numbers. Label "measured".
- This is an accounting calculation. After doing it once, check it with a second, separately written calculation. The four factors multiplied must give back the revenue change exactly. A separate script checks this.
- Put each product in one class: traffic problem, conversion problem, price problem, structural problem (Buy Box, stock; see module 3), or healthy.

**Check the Buy Box before calling it a conversion problem:**
- Sessions count every visitor to the listing, no matter who holds the Buy Box.
- Your conversion rate counts only units you sold yourself, but divides them by all Sessions.
- So when another seller holds the Buy Box, your conversion rate drops, for reasons unrelated to your ads or your listing.
- Check Buy Box share before calling anything a conversion problem.

**Compare with the whole store:**
- If whole-store data is available, put products outside the scope in the same table.
- If everything moved together, it's a store or market problem, not a single-product problem.
- If whole-store data is missing, say so. Don't guess.

---

## 5. Step 3: Compare with other periods (required)

**One sentence:** compare against each of the three comparison periods, registered in advance.

**Rules:**
- Compare against the main baseline, Alternate A and Alternate B (how to pick them: core rules section 9). Register all three before running any comparison code.
- Compare only products sold in every period being compared. List new and discontinued products separately.
- If a product can't be compared (new, relisted, changed ASIN), say which and why. That statement counts as a valid result.
- If a change sits inside the normal fluctuation range, write "too small to tell apart from normal ups and downs".

---

## 6. Step 4: Check whether totals hide differences (required)

**One sentence:** a combined number can hide products moving in opposite directions.

**Example:** products A and B have similar Sessions and the same starting conversion rate. Store-wide conversion is flat; broken down, A rose 30% and B fell 30%. The total looks fine, but both products changed a lot, and each needs its own explanation.

**Rules:**
- Break down every combined number: store-wide conversion, averages across products, totals across markets.
- If products split in direction or differ a lot, flag "the total hides differences" and show each product's own result.

**With several markets:**
- The same product doing badly in many markets points to the product itself (fit, price, reviews), not to ads.
- Markets moving in different directions rule out a single global cause.
- Always analyze each market separately. Never add markets together first and then split.

---

## 7. Step 5: Check where off-Amazon ads send people (required when off-Amazon ads exist)

**One sentence:** where each off-Amazon campaign really lands decides how it goes into the DEMO, and which sales you can't see.

**Example:** a Google ad leads to a distributor's listing on Amazon. What sells there never shows up in your reports.

**Rules:**
- Check where each off-Amazon campaign really lands: straight on Amazon, on your own site first, or somewhere you can't see sales (another seller, a distributor's listing). Fill in the first two for the DEMO as module 4 section 3 says.
- Clicks that end on another seller's offer or a page you can't see are an "unseen flow" (core rules 5.4: unseen is not 0). Never treat them as 0. Never use them to say the channel is inefficient.

---

## 8. Step 6: Outside context

**One sentence:** do outside research only when the breakdown points to the category or the market, and the user's own data can't tell the explanations apart.

**Rules:**
- Propose it to the user first. Whether to do it is their call.
- If web access is on, search. Remove brand and product names from search terms; describe the category instead.
- Trace every claim to an original source: official page, patent, paper, primary data. Many articles copying one blog count as one source.
- Each research question ends as one of three: confirmed, disproved, no reliable source found. "No reliable source found" is a complete answer. Never fill it in yourself.
- Note when you saw anything on a live web page. What you see today is not a fact about the analysis period.
- Research only decides the category, e.g. "this drop belongs to an external event". The amount always comes from the user's own data.
- Map every research result to specific products: "explained by outside factor" or "not explained by outside factor". Research that doesn't land on a product isn't finished.
- Calculate period-over-period and year-over-year changes yourself. Never take a search result's word for "sales are down this year".

---

## 9. Step 7: Pull it together (required)

**One sentence:** write a short "cause map": the same total change, several different problems underneath.

**Example:** "Total revenue −15% (measured), made of three things: product A's Sessions fell, about 80% of the drop (measured), pointing to a rank drop (inference, low confidence); product B didn't hold the Buy Box for two weeks (measured, structural flag); product C followed its category into a slow season (confirmed by outside research)."

**Cause map rules:**
- For each product: a one-sentence conclusion, the main evidence, what outside research added.
- Never deliver tables without this text.

**Then write what it means for action:** label it "business judgment" and keep it apart from the analysis.
- Where to push, where to stop or reduce, where to get data before acting.
- Channels with unseen flows never get "stop" or "reduce". Write "get data that can see that part, then decide".
- Without margin data: direction only, no amounts, no budget cuts or increases (core rules section 7: recommendations need margin data).
- Numbers keep their original labels. Being in a recommendation doesn't make them more reliable.

---

## 10. Format for every finding

**One sentence:** every finding has three parts. Missing any part means it isn't finished.

1. **Symptom:** the arithmetic result, with the number. Label "measured".
2. **Candidate explanations:** at least two competing ones. If there is only one, say why the others are ruled out.
3. **Data needed to tell them apart, and whether you have it:** have it, or missing. Missing data goes on the data request list as: what's missing → which number it affects → what precision level it would reach.

**Without that data:**
- Never write "because". Write "points to ..., needs ... to confirm".
- Still give the most likely direction, how sure, and what would confirm it (core rules section 8: a conclusion never stops at "can't tell").

**Example:** "Product A Sessions −70% (symptom, measured). Candidates: organic rank fell, or last year's same period had more ad spend. To tell them apart: rank history and last year's ad impressions (missing; added to the data request list). Most likely rank fell, because this year's ad impressions are flat while Sessions dropped (inference, low confidence)."

---

## 11. When to dig deeper on your own

**One sentence:** if the data you have can tell the explanations apart, dig deeper without asking.

**Rules:**
- Stop and ask only when you need new data or outside research.
- Before digging into a layer, write why it's worth it, e.g. it accounts for most of the change. Don't dig just because something looks odd.
- Stop when the result is something a person can act on, or when the data runs out.
- In the chat, give one summary paragraph. Details go in the analysis log; expand when the user asks.
- Findings outside ads (listing, price, stock) go into the report too.
- If the report will be shared with other teams, write them as observations about structure and channels, never as blame on a team.

---

## 12. The four-part revenue split

**One sentence:** split total revenue into four parts: baseline, on-Amazon ads direct, external events direct, unallocated. The four parts must add up to total revenue exactly, to the cent.

**The four parts:**

| Part | Plain meaning |
|---|---|
| Baseline | What you'd sell anyway, without this push |
| On-Amazon ads, direct | Bought after clicking an Amazon ad, minus people who would have bought anyway (module 2) |
| External events, direct | Caused by something other than ads: big sales, a viral post, a stockout (a stockout is negative) |
| Unallocated | What's left after the three parts above. There is no reliable way yet to split it across ads |

**Order:**
1. Baseline (section 13).
2. On-Amazon ads, direct (module 2).
3. External events, direct (section 14).
4. Unallocated = total revenue − baseline − on-Amazon direct − external direct (section 15).
5. Sum check and ranges (section 17).

Every part gets a "most likely value" and a "range". Before calculating, rank the methods for every number you'll estimate and write them into the plan. The main number uses the first one (core rules 5.7).

**Off-Amazon ads are not one of the four parts.** Off-Amazon ads are counted separately with the "Off-Amazon Attribution Recovery Model DEMO" and shown on their own next to the four parts (module 4).

**Full example (made-up numbers):** one product, one market, 30 days. Total revenue 1,000,000.

| Step | What | Result |
|---|---|---|
| 1 | Baseline: off-Amazon ads were paused for three weeks last month. Week 1 still had leftover effect from earlier ads, so skip it; use the daily non-ad sales from the last two weeks | 550,000 |
| 2 | On-Amazon direct: ad reports say 260,000, minus 60,000 from people who would have bought anyway | 200,000 |
| 3 | External direct: one week had a big event; compared with a market that got no extra off-Amazon spend | 60,000 |
| 4 | Unallocated: 1,000,000 − 550,000 − 200,000 − 60,000 | 190,000 |

Sum: 550,000 + 200,000 + 60,000 + 190,000 = 1,000,000.

The report must say clearly: unallocated is not "what off-Amazon ads brought", and not "money wasted". It is the part with no reliable way yet to split it (section 15).

**What data you need:**
- The Business Reports from section 2, plus the 4 weeks before the analysis period.
- On-Amazon ad reports (module 2).
- Whole-store sales for the same dates (to remove seasonality and as a comparison).
- Nice to have: a period of 3+ weeks with off-Amazon ads fully paused, and last year's same period.

---

## 13. Baseline: what you'd sell anyway, without this push

**One sentence:** what you'd sell with your normal ads and the people who find you on their own. The long-run effect built up by steady past advertising is included here too.

**Example:** off-Amazon ads were paused for three weeks last month. In week 1, earlier ads were still wearing off, so it doesn't count. In the last two weeks, daily non-ad sales averaged about 18,333. Times 30 days is about 550,000, the baseline in the section 12 example.

**Rules:**
- The period used to calculate the baseline (e.g. the pause), and each of the three comparison periods (main baseline, alternate A, alternate B; core rules section 9), must use the same method as the analysis period, including how "would have bought anyway" is subtracted.
- Write which method you used, and why you didn't use a better one.

**How to find it, best to worst:**
1. **Find a period with zero off-Amazon spend.** Baseline = daily non-ad sales in that period, scaled to this analysis period.
   - Skip the first week after the pause (default 1 week). Earlier ads are still wearing off. In markets that were ever paused for 3+ full weeks, you may estimate it from the data, up to 4 weeks (see details below).
   - Too early: leftover effect is still mixed in, so baseline is too high and unallocated too low. Too late: the long-run effect is fading too, so baseline is too low and unallocated too high. Write both biases.
   - Always check three things: is the daily level steady; did it hit a promotion or event; how far is it from the midpoint of the analysis period. If a check fails, still calculate. Fix what you can (e.g. remove the trend). If you can't, widen the range and lower confidence.
2. **Convert Best Seller Rank to sales.** Only with the right category, a reliable rank-to-sales relationship, and after calibrating with this product's own data in this market. Low confidence.
3. **If neither works, use how spend went up and down.** Compare each week's off-Amazon spend with its non-ad sales, and work back to "sales when off-Amazon spend is 0". Low confidence.

**Baseline of 0:** only when you can prove there are no organic sales, e.g. a brand-new product with no non-ad sales yet. A mature product at 0 means every sale is credited to ads. Not allowed.

**Seasonality:** adjust only when really needed.

**Details for Claude:**
- Leftover buffer default: 1 week. If this market was ever paused for 3+ full weeks in a row, estimate it from the data: when non-ad sales stop falling and return to their normal range. Max 4 weeks. Use the earliest stable full weeks after the buffer.
- Method 3 is the spend-variation method: weekly non-ad sales against this week's plus previous weeks' off-Amazon spend; take the level at "spend = 0".
  - Weeks where spend was changed because of how business was going must be listed and excluded before looking at sales.
  - If spend relates as strongly to the previous week's sales as to the next week's, spend is chasing demand. Label low confidence.
  - Use only the "spend = 0" level. Never use the slope (extra sales per extra unit of spend).
  - Precision level: widest range. Write the bias direction: baseline too low → unallocated too high.
  - Range: from 0 to the upper limit set by the sum rule.
- Seasonal adjustment: median change of the whole store over the same weeks, excluding new products. Category decline is estimated from this period's own data.

---

## 14. External events, direct: what things other than ads caused

**One sentence:** every known outside cause gets an amount and a range.

**Events to check:**
- Big sales, lightning deals, price changes, page changes
- Big events, sports events or holidays related to the category
- Influencers, press, viral posts (unpaid traffic)
- Competitor moves
- Stockouts, losing the Buy Box (negative)
- Growth from a new product launch itself (module 3)
- Demand pulled forward or pushed back around big sales

**Example:** during a big event week you added off-Amazon spend in the US but not in the UK. The UK also sold 20% more that week. So that 20% looks more like the event than off-Amazon ads.

**Rules:**
- Outside research only decides whether something belongs here. The amount always comes from the user's own data, e.g. comparing with a market or product that had the same event but no extra spend.
- Rising search interest measures searchers, not the user's sales. Never multiply revenue by it.
- If you write 0 here, write "checked, found nothing", and what you checked.

---

## 15. Unallocated: no reliable way yet to split it across ads

**One sentence:** total revenue minus baseline, on-Amazon direct and external direct is unallocated. Say it plainly: there is no reliable way yet to split it across ads.

**Example:** in the section 12 example, unallocated is 190,000. The report says: "190,000 can't be traced to a source yet. It may include organic orders set off by ads, and it may include error in the baseline estimate."

**What may be inside (for explanation only, no separate amounts):**
- Organic orders set off by ads, on-Amazon or off-Amazon.
- Orders from people who clicked an off-Amazon ad (off-Amazon ads are not one of the four parts, so they land here).
- People who saw an off-Amazon ad and later came back on their own.
- Error in the baseline and other estimates.
- Outside causes not yet known.

**Rules:**
- Never split unallocated across any ad or channel. Not by orders, spend, clicks, or any ratio.
- Never use the size of unallocated to prove that ads work or don't.
- Never use the off-Amazon DEMO number to explain, offset or split unallocated (module 4 section 5).
- Run items 1 and 2 in module 2 section 5 (do organic sales drop when ads are cut; is ad traffic eating organic traffic). Write the results into the unallocated note as observations. Don't move any amount because of them.
- Add: how much unallocated changes if the baseline is 5% or 10% too high or too low.
- Unallocated below zero: see section 16.

**Details for Claude:** Amazon's own help pages do say that ad traffic helps organic rank, but give no numbers (E14 in `08-external-evidence.md`). Studies with numbers (E15) can never be used to split unallocated.

---

## 16. When unallocated is negative

**One sentence:** first check for calculation errors, then whether off-Amazon ads hurt sales. Only if neither, attach a label.

**Check in order:**
1. **Two common errors:**
   - baseline (the three checks in section 13, seasonality);
   - "would have bought anyway": same method in both periods?
   Fix and recalculate if wrong.
2. **Did off-Amazon ads actually hurt organic sales?** All three must hold: irrelevant search term clicks surged while conversion collapsed; rank fell afterward; stockouts, Buy Box and competitors are ruled out. Actually check and write the result. Never assume it.
3. **If none of these, use three questions to choose a label.** They only choose a label. They never create or change a number.
   - Was demand used up early? A sales peak 1–4 weeks before the analysis period (big sale, discount), about the same size as this drop → label "demand pulled forward", goes to external direct. No data for the prior 4 weeks → write "can't tell", go to the next question. Don't guess.
   - Did the base level shift down? Rule out in order: competitors (they peaked, you hadn't before), stockouts, seasonality (needs last year's data). These go to external direct. If all are ruled out → stays in unallocated, labeled "unclassified".
   - Right after a big sale? First suspect a delayed effect. In the unallocated note write "possibly a delayed effect (diagnosis only)". This label can never be evidence of any ad effect.

**Reminder:** before big sales, people often wait, so sales dip first. Negative unallocated then is an outside cause by default. Never use it to say ads don't work.

---

## 17. Sum check and ranges

**Sum check:** the four parts add up to total revenue exactly, to the cent. Also check that the off-Amazon (DEMO) number is not in the sum.

**Ranges:** every part gets a middle 90% range (under the current assumptions, about a 90% chance the true number falls inside). Ranges come from a computer simulation: vary the uncertain numbers at random, recalculate thousands to tens of thousands of times, and see where results land.

**Details for Claude (simulation):**
- Fixed: measured numbers (total revenue, on-Amazon campaign totals).
- Varied: baseline error, cannibalization share, external direct estimates, and every other estimate.
- Each distribution is centered on the main table's most likely value. With the user's own data, use its spread. Without it, high/medium/low confidence use ±10% / ±25% / ±40%, labeled "default, no basis", and report whether conclusions change when ranges widen or narrow.
- Every run is a full scenario: draw inputs → baseline, on-Amazon direct, external direct → unallocated → four parts summing to total revenue. Any run that breaks the sum means the code is wrong.
- Drop physically impossible draws (e.g. a ratio above 1) and report how many.
- Fix the random seed (so every rerun gives the same result). Check every 2,000 runs; stop when simulation error is under 1% of the range width; max 50,000 runs.
- Report the middle 90% range for every number, and which uncertain input widens the unallocated range most. That input is the first item on the data request list.
- The simulation only carries uncertainty forward. Never tune it to hit a target.

---

## 18. What to hand over (four-part split)

1. **The four parts:** amount, share of total revenue, most likely value and 90% range, labels, script number.
2. **The unallocated note:** what may be inside, the change if baseline is 5% or 10% too high or too low, and the observations from module 2's evidence checks.
3. **If off-Amazon ads ran:** the off-Amazon table on its own, next to the four parts (module 4 section 4).
4. **Data request list:** sorted by how much each item would narrow the unallocated range. Usually at the top:
   - a test switching ads on and off, staggered by product or market;
   - daily rank data.
