# US Government Bids for AI agents

Ask your agent for open government bids and it searches SAM.gov and state, county and city procurement portals, then answers with the buyer, the place, the due date and a link to each official posting. The basic search is free and needs no account. Deeper searches run on Talcoe's Apify Actors and bill your own Apify account per bid.

The same repository installs in Hermes Agent, Claude Code, OpenAI Codex and Gemini CLI.

![US Government Bids](assets/banner.png)

## What you can ask

- "Find open roofing bids in Texas due before the end of the month."
- "Which janitorial bids were posted in New York this week?"
- "Show SAM.gov notices for NAICS 561720 with a service disabled veteran owned set-aside."
- "Give me every open paving bid from school districts due in the next 30 days."
- "Here is my company. Which of these bids should we go after?"
- "Check for new HVAC bids in New Jersey every morning."

## How it works

The plugin adds two MCP servers and three skills. Talcoe LLC, the author of this plugin, runs the `gov-bids` server and publishes both Apify Actors, and Talcoe is paid for each Scraper run and each bid the paid tools return. The skills tell the agent to search free first and to say why before it uses a paid tool.

| Server | What it searches | Account | Cost |
|---|---|---|---|
| `gov-bids` (talcoe.com/api/mcp) | The open bids Talcoe collects each morning from SAM.gov, BidNet Direct, state purchasing portals, local agency bid portals and city and county websites. On December 24, 2026 it held 26,067 open bids, 14,642 of them sorted into 46 trades, and 8,768 SAM.gov notices. Up to 50 results per search. | None | Free |
| `gov-bids-apify` (Apify's hosted MCP server) | **Search API**: a nightly index of more than 20,000 open bids from every source we read, with paging, buyer type, NAICS, set-aside and document filters, and the full record of any bid. **Scraper**: a live read of the portals with buyer contacts, document facts, past federal award prices and saved searches that return only new bids. | Your Apify account (a free one works) | Per bid, see [Pricing](#pricing) |

The Scraper reads SAM.gov, BidNet Direct, Bonfire (398 agency portals), PlanetBids (323 agencies), OpenGov, Public Purchase, CivicPlus city and county sites, New York City, Chicago and Philadelphia, and 35 state portals. The free server covers SAM.gov, BidNet Direct, the state portals, local agency portals and the city and county websites. Each search shows up to 50 bids with the title, buyer, place, due date and link. The paid tools add later pages, the full record of a bid with its description and documents, more filters, buyer contacts, a live read of the portals and saved searches.

## Install

### Hermes Agent

The plugin needs Hermes 0.23.0 or newer, and installs with two commands.

```bash
hermes plugins install musama000/us-government-bids-plugin --no-enable
hermes plugins enable us-government-bids
```

The free `gov-bids` server works right away with no sign in. To use the paid tools, sign in to Apify once. The package's `mcp.json` has no field for OAuth, so first add this entry to `~/.hermes/config.yaml` (put it under your existing `mcp_servers:` line if you have one):

```yaml
mcp_servers:
  gov-bids-apify:
    url: "https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/government-bids-search-api"
    auth: oauth
    trust: untrusted
```

Then run this in a terminal, because Hermes opens Apify's sign in page in your browser. Start a new session (or run `/reload-mcp`) when it finishes.

```bash
hermes mcp login gov-bids-apify
```

Keep `trust: untrusted` in that entry. On Hermes 0.23 a `config.yaml` entry replaces the package's settings for that server, so an entry without it would run the paid tools with no approval prompt. From Hermes 1.0.0 an entry that leaves `trust` out keeps the package's untrusted setting.

The plugin marks both servers as untrusted, so Hermes asks before each tool call. Answer Always on the free search tools once if you do not want to be asked again; each paid call still asks and shows what it costs. The paid server also has a budget of USD 5 per chat, and a paid call that would pass it asks again. Scheduled jobs cannot answer these prompts, so a cron job's calls are refused until you change `trust` to `full` in that server's `config.yaml` entry yourself. For the free server that means adding a `gov-bids` entry with `url: "https://talcoe.com/api/mcp"` and `trust: full`, because an entry that sets only `trust` has no URL and cannot connect.

### Claude Code

```bash
claude plugin marketplace add musama000/us-government-bids-plugin
claude plugin install us-government-bids@talcoe
```

For the paid tools, run `/mcp`, pick `gov-bids-apify` and choose Authenticate. The plugin adds the commands `/us-government-bids:bids`, `/us-government-bids:bid-watch` and `/us-government-bids:bid-check`.

If your Claude account already has the Talcoe Government Bids connector, Claude Code uses that connector in place of the plugin's free server, since both are the same server.

### OpenAI Codex

```bash
codex plugin marketplace add musama000/us-government-bids-plugin
codex plugin add us-government-bids@talcoe
codex mcp login gov-bids-apify
```

The last command signs you in to Apify for the paid tools. Codex loads the skills and both servers.

### Gemini CLI

```bash
gemini extensions install https://github.com/musama000/us-government-bids-plugin
```

For the paid tools, run `/mcp auth gov-bids-apify` inside Gemini CLI. The extension adds the three skills and both servers, and Gemini CLI starts the right skill from your question.

### Other apps

The root `plugin.json`, `mcp.json` and `skills/` follow the open Agent Plugins format, which Cursor and Grok Build also read. We have not installed the plugin in those apps. Any MCP client can add the servers directly:

- Free: `https://talcoe.com/api/mcp` (streamable HTTP, no sign in)
- Paid: `https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/government-bids-search-api` (streamable HTTP, sign in with Apify through OAuth)

## Skills and commands

- **find-government-bids** searches by work type, place and dates, free first, and answers with one table.
- **watch-new-bids** runs a saved search that returns only bids it has not returned before, and explains how to schedule it in Apify or in the agent.
- **qualify-bids** sorts bids into Bid, Maybe and Skip for your company, using the bid text and document facts, and lists what to confirm in the solicitation.
- In Claude Code, the commands `bids`, `bid-watch` and `bid-check` start each skill.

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

A run capped at 100 bids costs at most USD 0.605. The skills tell the agent to set that cap on every paid call and to ask you before anything estimated over USD 1.00. A free Apify account includes monthly usage credit, so you can try the paid tools without a card.

## What it sends where

- **No local code.** The plugin is instructions and server addresses only. It runs no shell commands, starts no background process, stores no credentials and sends no telemetry.
- **Free server.** Each search sends its filters (keywords, trades, states, codes, dates) to talcoe.com. Talcoe uses them to answer that request and does not store them.
- **Paid server.** Each call goes to Apify's hosted MCP server at mcp.apify.com and is billed to your Apify account. Scraper runs happen in your account: their input and results stay in your Apify storage for your plan's retention period, and Talcoe does not see them. A saved search keeps the ids of bids it returned in a key-value store in your account for 180 days. The Search API runs on Talcoe's Apify account; its log keeps the endpoint path (which names the bid for a single bid lookup), the result count and the time of each request, but not your search words. Talcoe also sees usage counts and charges for its Actors.
- **Sign in.** Apify sign in happens in your agent app through OAuth. The app stores the token; the plugin never holds it.

The full policy is at [talcoe.com/apps/agents/privacy](https://talcoe.com/apps/agents/privacy), and Apify's own [privacy policy](https://apify.com/privacy-policy) covers the paid runs. The terms of use are at [talcoe.com/apps/agents/terms](https://talcoe.com/apps/agents/terms).

## Good to know

- The official posting is the record. Buyers move due dates and add amendments, so read the posting and its attachments before you bid.
- A sources sought notice or presolicitation is market research or an early notice. You cannot bid on it yet.
- The free list and the Search API index are built each morning. The Scraper reads the portals at the time of the run.
- Talcoe is independent and is not affiliated with SAM.gov, the General Services Administration or any portal listed here.

If you would rather get new bids by email each morning without an agent, [Talcoe Bid Alerts](https://talcoe.com/bids) sends them for the trades and states you pick.

## Checked

On December 3, 2026 the plugin passed the plugin validators of Hermes Agent (current main), Claude Code 2.1.335 and Gemini CLI 0.72.0. It installed in Hermes Agent, Codex 0.173.0 and Gemini CLI 0.72.0 with both servers loading, and Hermes and Gemini CLI listed all three skills. In Claude Code it answered a live search end to end through the free server. The Apify sign in flow was not repeated in each app.

## Support

Write to hello@talcoe.com or [open an issue](https://github.com/musama000/us-government-bids-plugin/issues) with a question, a missing portal or a bid that looks wrong. The docs are at [talcoe.com/apps/agents](https://talcoe.com/apps/agents).

## License

The plugin is released under the MIT license; see [LICENSE](LICENSE).
