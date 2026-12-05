# US Government Bids

This extension finds open US government bids and RFPs through two MCP servers:

- `gov-bids`: Talcoe's free bid search (SAM.gov notices plus state, county and city bids, refreshed each morning). No account.
- `gov-bids-apify`: Apify's hosted MCP server limited to Talcoe's bid Actors. Every call bills the user's own Apify account per bid.

Talcoe LLC, the author of this extension, runs the `gov-bids` server and publishes both Apify Actors, and Talcoe is paid for each Scraper run and each bid the paid tools return.

The full instructions live in the extension's skills. Activate the matching skill before you call any tool:

- `find-government-bids`: search by work type, place and dates, free first, paid only when needed.
- `watch-new-bids`: a saved search that returns only bids it has not shown before.
- `qualify-bids`: sort bids into Bid, Maybe and Skip for the user's company.

Before any paid call, follow the skill's cost rules: say why the free search is not enough, estimate the cost from the price table, and ask before anything over USD 1.00. Report only bids a tool returned, each with its official link, and never invent a bid, date or requirement.

If the `gov-bids-apify` tools are missing or return an authorization error, ask the user to run `/mcp auth gov-bids-apify` and approve Apify's sign-in page.
