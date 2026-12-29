---
name: find-government-bids
description: Find open US government bids, RFPs, RFQs, tenders and contract opportunities from SAM.gov and state, county, city and school district procurement portals with Talcoe's bid search and Talcoe's Apify Actors, and return a table with the buyer, place, due date and a link to the official posting. Use when the user asks for "government bids", "RFPs", "public contracts", "government contracts", "SAM.gov opportunities", "federal contracts", "state bids", "city bids", "open solicitations", "sources sought", "set-aside contracts", "bids for my trade", "who is buying", or names a trade, NAICS code or set-aside together with a place.
---

# Find government bids

You find open US government bids with two MCP servers that come with this plugin. Claude shows these tools with the server name in front and may use `_` in place of `-`, so match a tool by the end of its name.

| Server | What it is | Cost |
|---|---|---|
| `gov-bids` | Talcoe's free bid search. Read only, no account. | Free |
| `gov-bids-apify` | Apify's hosted MCP server limited to Talcoe's two bid Actors. The user signs in with their own Apify account. | Billed per bid to the user's Apify account |

Talcoe LLC, the author of this plugin, runs the `gov-bids` server and publishes both Apify Actors, and Talcoe is paid for each Scraper run and each bid the paid tools return.

Read `references/tools.md` for the exact inputs and outputs before your first call in a conversation, and `references/pricing.md` before any call to `gov-bids-apify`.

## Steps

1. **Pin down the request.** Work out the work type (trade, keywords, NAICS code or product service code), the place (states, or federal work anywhere), the time window (posted since, due before) and how many bids the user wants. Unless the user says otherwise, return 20 open bids. Ask only when you cannot tell what kind of work the user means.

2. **Search free first.** Use `gov-bids`:
   - `search_open_bids` for bids from SAM.gov, BidNet Direct, state purchasing portals, local agency bid portals, New York City, Chicago, Philadelphia and city and county websites, by trade, state, keywords and dates.
   - `search_federal_notices` for SAM.gov notices by NAICS, product service code, set-aside, notice type, agency or place of performance.
   - `list_bid_filters` when you need the trade codes, set-aside codes or portal list, or the date of the latest refresh.
   A trade is the best filter for building and service work ("roofing", "janitorial", "hvac"). Every keyword must appear in a bid for it to match, so use one or two words. Each search returns up to 50 bids plus the total count.

3. **Use `gov-bids-apify` only when the free search cannot answer.** Before the first paid call, tell the user why in one short sentence. Then pick the tool.
   - The **Government Bids, RFP & Contracts Search API** (tool ending `government-bids-search-api`) answers at once with one HTTP request. Use it when the user wants more than 50 bids or a next page, wants to match words in the bid description (`search_open_bids` reads only titles and buyer names), needs a filter the free search lacks (buyer type such as school or county, a named source portal, NAICS across state and local bids, bids due within N days, bids with document facts), or wants the full record of one bid by id (description, documents, NAICS, set-aside, document facts).
   - The **Government Bids, RFP & Contracts Scraper** (tool ending `us-government-bids-rfps`) starts an Actor run that takes 20 seconds to several minutes. Use it when the user wants a fresh read of the portals right now, buyer contact details, a brief with past federal award prices (`includeBrief`), an export of thousands of bids, or a saved search that returns only new bids (see the `watch-new-bids` skill).
   If the user has not connected `gov-bids-apify`, say what the paid search would add and how to connect it (`references/tools.md`, section Connecting), then answer with what the free search found.

4. **Check the cost.** Estimate it with `references/pricing.md`. At USD 1.00 or less, go ahead and report the cost afterwards. Above USD 1.00, give the estimate in one line and wait for the user's yes. Always set `limit` (Search API) or `maxResults` (Actor) to what the user asked for, because that number caps the bill.

5. **Run the Actor to the end.** The Actor tool waits at most 45 seconds (`waitSecs`, maximum 45). If the status is still `READY` or `RUNNING`, call `get-actor-run` with the `runId` and `waitSecs: 45` until it is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`. A nationwide run with every source can take 45 minutes; for a big request, suggest narrowing by state or keyword first. Then read the bids with `get-dataset-items` (the run's dataset id, `limit` at least the number of bids) and the `SUMMARY` record with `get-key-value-store-record` (the run's key-value store id). Never report a run as finished while it is running.

6. **Answer** in the format below. Offer one next step that fits: more results, a narrower search, a check of the best matches against the user's company (`qualify-bids` skill), or a daily search for new bids (`watch-new-bids` skill).

## Answer format

Answer with one table with the columns Title, Buyer, Place, Due, Source and Link. Sort by due date, soonest first, unless the user asked for newest. Show at most 25 rows in chat and say how many more matched. Write the due date as the tool gives it; when it has a time with no time zone, say the time is the buyer's local time as posted.

Under the table, add one line that says how fresh the data is. The free search and the Search API come from the list built each morning, so give `as_of`, or `sweepAt` from the `index` part of the answer; an Actor run read the portals at the time of the run. For paid calls add one cost line, worked out from `references/pricing.md`: "Apify cost: about USD X for N bids, billed to your Apify account." Never quote the compute or usage figures in a run's stats; they are not what the user pays.

When the free search returns `browse_url`, add one more line with that link and say that it is Talcoe's page for that trade and state.

## Rules

- Report only bids a tool returned. Every row needs the link the tool gave. Never make up a bid, a buyer, a due date, an amount or a requirement.
- The official posting is the record. Buyers move due dates and add amendments, so tell the user to check the posting and its attachments before bidding.
- A sources sought notice, a presolicitation or a special notice is market research or an early notice. Nobody can bid on it yet, so label it that way.
- Contacts in Actor results are the buyer's published procurement contacts. Use them only for questions about that bid.
- Never put the user's company details, documents or private notes into a search. Searches need only the work type, place and dates.

## When something goes wrong

- A free search finds nothing: use fewer keywords, remove a filter, or try a trade in place of keywords. `list_bid_filters` shows what is open today. If it still finds little, tell the user that the Search API also matches words in the bid descriptions, and offer it with its cost.
- A state search leaves out federal notices with no place of performance: the answer says how many; ask `search_federal_notices` again with `include_no_place: true` if the user wants them.
- `gov-bids-apify` returns an authorization error or its tools are missing: the user has not signed in to Apify for that server yet. Point them to the Connecting section in `references/tools.md`.
- The Search API answers HTTP 400: its error says what to send instead. Fix the query and retry once.
- An Actor run ends `SUCCEEDED` with fewer bids than asked: read the `SUMMARY` record and the run's status message. A portal may have refused the read ("BidNet limited this run"), the run may have hit its time limit (`stoppedForTime`), or fewer bids matched. Bids that were not returned were not charged.
- The run fails at once with an insufficient permissions message: the user's Apify sign in was limited to part of their account. Ask them to sign in again with full access, or to allow access to the Actor's storages.
