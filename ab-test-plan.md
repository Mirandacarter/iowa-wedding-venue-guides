# A/B Test Plan: Prairie Vow Guide

**Site:** https://mirandacarter.github.io/iowa-wedding-venue-guide/
**Page tested:** Homepage (index.html)
**Plan committed:** week of November 9, 2026 (before any trials run)
**Launch by:** Tuesday, November 17, 2026

## The question

Does adding a starting price to the homepage tagline make a couple more likely to click into the venue guide?

## The four parts

| Part | My test |
|---|---|
| **Unit** | One AI visitor = one brand-new chat, memory turned off |
| **Assignment** | Each trial gets A or B at random, using RANDBETWEEN in a spreadsheet |
| **Treatment** | Version B adds "Venues start at $300." to the tagline. Everything else stays the same. |
| **Outcome** | Would they click to look at the venues? Yes = 1, anything else = 0 |

## Version A (control, current homepage)

> Prairie Vow Guide
> Plan an Iowa City Wedding Without Guessing at Prices.
> Honest wedding prices for the Iowa City area.
>
> Affordable Wedding Venues in Iowa City: Spaces with a rental fee under $2,500, such as park shelters and a restored depot.
> Small Wedding Venues in Iowa City: Intimate rooms and gardens for 10 to 60 guests.
> Iowa City Wedding Vendors: Photographers, caterers, florists, bakers, DJs, and rental companies, with sample pricing.

## Version B (treatment)

> Prairie Vow Guide
> Plan an Iowa City Wedding Without Guessing at Prices.
> Honest wedding prices for the Iowa City area. Venues start at $300.
>
> Affordable Wedding Venues in Iowa City: Spaces with a rental fee under $2,500, such as park shelters and a restored depot.
> Small Wedding Venues in Iowa City: Intimate rooms and gardens for 10 to 60 guests.
> Iowa City Wedding Vendors: Photographers, caterers, florists, bakers, DJs, and rental companies, with sample pricing.

Only the tagline line is different.

## The prompt (word for word, every trial)

    You are a couple in Iowa City planning a wedding for about 100 guests on a tight budget. Read the text of this wedding planning website's homepage and decide whether you would click to look at the venues it lists. Answer yes or no, then give one sentence of reasoning.

    [paste the text of version A or version B]

## Held fixed in every trial

- Persona and task: same prompt word for word
- Homepage given as pasted text
- Model: Claude Sonnet 5.5 (same model for every trial)
- Memory: off
- A new chat for every trial

## How many trials

- At least **50 per version** (D3 requirement), so about **100 trials total**
- If my plan limits how many messages I can send, I'll run them over several days, using the same model each time

## Randomization

1. In the sheet, type `=IF(RANDBETWEEN(0,1)=0,"A","B")` in B2 and fill down to B101
2. Copy the column and paste as values so it stops changing
3. Run the trials in row order

## Scoring rule (set before I see any answers)

- Only an answer that **starts with "yes"** counts as 1
- Everything else ("no," "maybe," etc.) counts as 0
- I keep the full answer in the file and **never rerun a trial**

## What I record (one row per trial)

trial, version, date, model, answer, outcome (1/0), full output

## Analysis plan

When all trials are in, I count once using the eight cells from Session 18:

- Yes share for A and for B
- Difference (B minus A)
- Standard error, z, and two-sided p value
- 95% confidence interval for the difference
- Significance bar: p < .05

## Demo fair

Version A is the live homepage (index.html). Version B will be saved as index-b.html so both versions can be shown side by side.

## Limits

This shows how an AI model, told to act like a budget-minded couple, reads my homepage. It does not show what real couples would do, and the result might change with a different model or a reworded prompt.
