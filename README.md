# US Government Bids for Claude

Ask Claude for open government bids and it searches SAM.gov and state, county and city procurement portals, then answers with the buyer, the place, the due date and a link to each official posting. The basic search is free and needs no account. Deeper searches run on Talcoe's Apify Actors and bill your own Apify account per bid.

This branch holds the plugin for Claude. The [main branch](https://github.com/musama000/us-government-bids-plugin) holds the same skills packaged for other agent apps.

## What you can ask

- "Find open roofing bids in Texas due before the end of the month."
- "Which janitorial bids were posted in New York this week?"
- "Show SAM.gov notices for NAICS 561720 with a service disabled veteran owned set-aside."
- "Give me every open paving bid from school districts due in the next 30 days."
- "Here is my company. Which of these bids should we go after?"
- "Check for new HVAC bids in New Jersey every morning."

## How it works

The plugin adds two connectors and three skills. Talcoe LLC, the author of this plugin, runs the `gov-bids` server and publishes both Apify Actors, and Talcoe is paid for each Scraper run and each bid the paid tools return. The skills tell Claude to search free first and to say why before it uses a paid tool.

| Connector | What it searches | Account | Cost |
|---|---|---|---|
| `gov-bids` (talcoe.com/api/mcp) | The open bids Talcoe collects each morning from SAM.gov, BidNet Direct, state purchasing portals, local agency bid portals and city and county websites. On December 24, 2026 it held 26,067 open bids, 14,642 of them sorted into 46 trades, and 8,768 SAM.gov notices. Up to 50 results per search. | None | Free |
| `gov-bids-apify` (Apify's hosted MCP server) | **Search API**: a nightly index of more than 20,000 open bids from every source we read, with paging, buyer type, NAICS, set-aside and document filters, and the full record of any bid. **Scraper**: a live read of the portals with buyer contacts, document facts, past federal award prices and saved searches that return only new bids. | Your Apify account (a free one works) | Per bid, see [Pricing](#pricing) |

The Scraper reads SAM.gov, BidNet Direct, Bonfire (398 agency portals), PlanetBids (323 agencies), OpenGov, Public Purchase, CivicPlus city and county sites, New York City, Chicago and Philadelphia, and 35 state portals. The free server covers SAM.gov, BidNet Direct, the state portals, local agency portals and the city and county websites. Each search shows up to 50 bids with the title, buyer, place, due date and link. The paid tools add later pages, the full record of a bid with its description and documents, more filters, buyer contacts, a live read of the portals and saved searches.

The paid tools need one Apify sign in. Claude shows `gov-bids-apify` with a choice to authenticate, and Apify's sign in page opens in your browser.

If your Claude account already has the Talcoe Government Bids connector, Claude uses that connector in place of the plugin's free server, since both are the same server.

## Skills and commands

- **find-government-bids** searches by work type, place and dates, free first, and answers with one table.
- **watch-new-bids** runs a saved search that returns only bids it has not returned before, and explains how to put it on a schedule in Apify or in Claude.
- **qualify-bids** sorts bids into Bid, Maybe and Skip for your company, using the bid text and document facts, and lists what to confirm in the solicitation.
- The commands `bids`, `bid-watch` and `bid-check` start each skill.

## Pricing

The plugin is free, and so is the `gov-bids` server. Paid tools bill your own Apify account at the Apify Store prices below (December 3, 2026). Talcoe never sees your card.

| What | Price |
|---|---|
| Search API, per bid returned | USD 0.008 |
| Search API, searches with no results and `/stats` | free |
| Scraper, per run | USD 0.005 |
| Scraper, per bid, Apify Free and Starter plans | USD 0.006 |
| Scraper, per bid, Scale plan | USD 0.0054 |
| Scraper, per bid, Business plan and above | USD 0.0048 |
| Document facts and briefs | no extra charge |

A run capped at 100 bids costs at most USD 0.605. The skills tell Claude to set that cap on every paid call and to ask you before anything estimated over USD 1.00. A free Apify account includes monthly usage credit, so you can try the paid tools without a card.

## What it sends where

- **No local code.** The plugin is instructions and two server addresses. Nothing in it runs on your computer, and it sends no telemetry.
- **Free server.** Each search sends its filters (keywords, trades, states, codes, dates) to talcoe.com. Talcoe uses them to answer that request and does not store them.
- **Paid server.** Each call goes to Apify's hosted MCP server at mcp.apify.com and is billed to your Apify account. Scraper runs happen in your account: their input and results stay in your Apify storage for your plan's retention period, and Talcoe does not see them. A saved search keeps the ids of bids it returned in a key-value store in your account for 180 days. The Search API runs on Talcoe's Apify account; its log keeps the endpoint path (which names the bid for a single bid lookup), the result count and the time of each request, but not your search words. Talcoe also sees usage counts and charges for its Actors.
- **Sign in.** Apify sign in happens in Claude through OAuth. Claude keeps the sign in; the plugin never holds it.

The full policy is at [talcoe.com/apps/agents/privacy](https://talcoe.com/apps/agents/privacy), and Apify's own [privacy policy](https://apify.com/privacy-policy) covers the paid runs. The terms of use are at [talcoe.com/apps/agents/terms](https://talcoe.com/apps/agents/terms).

## Good to know

- The official posting is the record. Buyers move due dates and add amendments, so read the posting and its attachments before you bid.
- A sources sought notice or presolicitation is market research or an early notice. You cannot bid on it yet.
- The free list and the Search API index are built each morning. The Scraper reads the portals at the time of the run.
- Talcoe is independent and is not affiliated with SAM.gov, the General Services Administration or any portal listed here.

If you would rather get new bids by email each morning without a chat, [Talcoe Bid Alerts](https://talcoe.com/bids) sends them for the trades and states you pick.

## Checked

On December 24, 2026 this version passed the plugin check of Claude Code 2.1.356 with its directory profile, and in Claude Code it answered two live searches end to end through the free server. The Apify sign in flow was not repeated.

## Support

Write to hello@talcoe.com or [open an issue](https://github.com/musama000/us-government-bids-plugin/issues) with a question, a missing portal or a bid that looks wrong. The docs are at [talcoe.com/apps/agents](https://talcoe.com/apps/agents).

## License

The plugin is released under the MIT license; see [LICENSE](LICENSE).
