---
description: Check government bids against your company and sort them into Bid, Maybe or Skip with reasons
argument-hint: "bid links or ids, then the company profile"
---

Use the `qualify-bids` skill from this plugin. The request is the text that follows this command.

Collect the company profile first (work, service area, NAICS codes, certifications and set-aside status, bonding, insurance, licenses, preparation time), asking only for what is missing. Then check each bid and answer with one table: Bid, Due, Verdict, Why, To confirm. Quote the bid text that decides each verdict, mark unknowns as unknown, and end by telling the user to read the solicitation and its amendments before bidding.
