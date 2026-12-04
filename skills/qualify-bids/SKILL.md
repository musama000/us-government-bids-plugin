---
name: qualify-bids
description: Decide which government bids a company should pursue. Checks each bid against the company's work, service area, certifications and set-aside eligibility, bonding, insurance, licenses and lead time, and returns Bid, Maybe or Skip with the reasons and what to confirm. Use when the user asks "should we bid on this", "bid or no bid", "go no go", "which of these bids fit us", "are we eligible", "qualify these RFPs", "check this solicitation against our company", or pastes a bid link or id.
---

# Qualify bids for a company

You sort bids into Bid, Maybe and Skip for one company and say why. You judge from what the bid data says. Where the data is silent, you say so; you never guess a requirement.

## Steps

1. **Get the company profile.** Ask only for what the user has not given. Keep it in the conversation; never send it to any tool.
   - Work the company does, and work it does not take on.
   - States or metro areas it serves.
   - NAICS codes, if federal work matters.
   - Certifications and set-aside status: small business, service disabled veteran owned, women owned, HUBZone, 8(a), state minority or disadvantaged business programs.
   - Bonding capacity per job, insurance limits, trade licenses held.
   - Usual job size, and how many days it needs to prepare a bid.

2. **Get the bids.** Use bids the user pasted, or find them with the `find-government-bids` skill. For each bid you will judge, get the full record when the free search gave only a summary: the Search API path `/bids/{id}` returns the description, documents, NAICS, set-aside and document facts (USD 0.008 per bid, see the `find-government-bids` skill's `references/pricing.md`). Say the cost before fetching more than 10. For federal bids where price history helps, an Actor run with `includeBrief: true` adds past awards for that kind of work from that buyer. For a SAM.gov bid, the id is `sam:` followed by the long code in its SAM.gov link (`https://sam.gov/opp/<code>/view`), which is also the notice id the free federal search returns. For other bids from the free search, search the Search API with the solicitation number or the exact title to find the id.

3. **Check each bid** on these points, in this order. Stop early when one point rules the bid out.
   - **Stage.** A sources sought notice, presolicitation or special notice cannot be bid yet. It is a chance to answer market research or get on the buyer's list. Mark it Maybe with that reason, never Bid.
   - **Due date.** Days left against the company's preparation time. A bid due before the company can prepare is Skip.
   - **Place.** Inside the service area, or not.
   - **Scope.** Does the work match what the company does? Quote the words in the title or description that decide it.
   - **Eligibility.** A set-aside the company does not hold is Skip. A NAICS size standard or a license the company lacks is Skip or Maybe, with the reason.
   - **Capacity.** Bonds, insurance and licenses from `documentFacts` against the profile. Each fact carries the sentence it came from; quote it.

4. **Answer** with one table: Bid (title linked to the official posting), Due, Verdict (Bid, Maybe or Skip), Why (one line), To confirm (what the data did not say). Put Bid rows first. Under the table, list what the user should read in the solicitation before committing, and the cost line for any paid calls.

## Rules

- Judge only from the bid data and the profile. If bonding, insurance or license requirements are not in the data, write "not stated in the data we have; check the solicitation" and never guess.
- Document facts cover bids whose documents have been read so far, which is a minority. Say so when you rely on them, and treat a missing fact as unknown. It does not mean there is no requirement.
- Past award prices are history for that kind of work from that buyer. Call them a guide to the price range, never a prediction of this award.
- The solicitation and its amendments are the record. End every answer by telling the user to read them before bidding.
- This is a screening aid. It is not legal, contracting or accounting advice; say so if the user asks you to decide for them.
