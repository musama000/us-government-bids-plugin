# What a search costs

Prices on the Apify Store on December 3, 2026. The free server `gov-bids` costs nothing. Everything on `gov-bids-apify` bills the user's own Apify account; Talcoe never sees the user's card.

| What | Price |
|---|---|
| Search API, each bid returned by `/search` or `/bids/{id}` | USD 0.008 |
| Search API, a search that matches nothing, and `/stats` | free |
| Actor run start | USD 0.005 per run |
| Actor, each bid returned, Apify Free and Starter plans | USD 0.006 |
| Actor, each bid returned, Apify Scale plan | USD 0.0054 |
| Actor, each bid returned, Apify Business plan and above | USD 0.0048 |
| Actor document facts and brief | no extra charge |

The Search API starts no run, so it has no start fee. A bid is charged once per answer that returns it, so asking for the same page twice charges twice. In a saved search with `onlyNew`, a bid the search returned before is not returned or charged again.

## Working out an estimate

- Search API: bids requested (the `limit`, or the expected total when paging) × USD 0.008. For example, 25 bids cost USD 0.20.
- Actor: USD 0.005 per run + `maxResults` × USD 0.006 at most. For example, a run capped at 100 bids costs at most USD 0.605.
- When you do not know the plan, use the Free plan price; the user may pay less.

## The cost line in your answer

After paid calls, give one line worked out from this table and the number of bids actually returned: "Apify cost: about USD 0.21 for 25 bids, billed to your Apify account." A run's `stats` and usage figures are Apify's compute counters, not the bill, so never quote them.

A free Apify account includes monthly usage credit, so a user can try the paid tools without a card.
