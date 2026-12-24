# Tools and their inputs

Checked against the live servers on December 3, 2026, and the free server's coverage was read again on December 24, 2026. This file uses each tool's base name; your app may add the server name in front or use `_` in place of `-`.

## Free server `gov-bids` (https://talcoe.com/api/mcp)

No account and no sign in. All three tools only read. Results come from the list Talcoe builds each morning and hold only bids whose due date has not passed. It covers SAM.gov, BidNet Direct, state purchasing portals, local agency bid portals, New York City, Chicago, Philadelphia and city and county websites, and `list_bid_filters` gives the list of the day with its counts.

### `search_open_bids`

Bids from every portal on the morning list: SAM.gov, BidNet Direct, state purchasing portals, local agency bid portals, and city and county websites.

| Input | Type | Meaning |
|---|---|---|
| `keywords` | string | Words to find in the bid title or buyer name. Every word must appear. |
| `trades` | list of strings | Trade names or codes, such as `roofing`, `hvac`, `janitorial`, `it`. `list_bid_filters` lists all of them. Bids that fit no trade are found only by keywords. |
| `states` | list of strings | Two letter codes or names (`TX`, `New York`). Federal bids with no single state drop out when states are given. |
| `posted_since` | `YYYY-MM-DD` | Bids posted on or after this date. |
| `due_before` | `YYYY-MM-DD` | Bids due on or before this date. |
| `limit` | 1 to 50 | Default 20. |

The answer holds `as_of` (date of the list), `total_matches`, `shown`, `bids` (each with `title`, `buyer`, `states`, `due`, `posted`, `source`, `trades`, `url`), and sometimes `browse_url` (a page on talcoe.com with the same list) and a `note`.

### `search_federal_notices`

It searches SAM.gov notices only and returns the federal fields.

| Input | Type | Meaning |
|---|---|---|
| `keywords` | string | Words in the title, description or solicitation number. Every word must appear. |
| `naics` | list | NAICS codes or prefixes of 2 to 6 digits (`561720`, `5617`). |
| `psc` | list | Product service codes or prefixes (`S201`, `S2`). |
| `set_asides` | list | `SBA` (total small business), `SDVOSBC` (service disabled veteran owned), `WOSB` (women owned), `HZC` (HUBZone), `8A`, `NONE` (open to all), and others listed by `list_bid_filters`. |
| `notice_types` | list | Any of `solicitation`, `combined`, `presolicitation`, `sources_sought`, `special_notice`. Empty means all five. |
| `states` | list | Place of performance states. |
| `include_no_place` | boolean | With states given, also return notices that name no place of performance. |
| `agency` | string | Words in the department or office name (`veterans affairs`, `army`). |
| `posted_since`, `due_before` | `YYYY-MM-DD` | Date limits. |
| `limit` | 1 to 50 | Default 20. |

Each notice has its notice id, solicitation number, agency, set-aside, NAICS codes, due date, the opening lines of its description and its SAM.gov link.

### `list_bid_filters`

It takes no input. It lists every trade with its code and open count, the states, the portals read each morning with their open counts, the SAM.gov notice types and set-asides with their counts, and the date of the latest refresh.

## Paid server `gov-bids-apify` (Apify hosted MCP)

The server address is `https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/government-bids-search-api`. Each call bills the user's own Apify account. Besides the two tools below, the server has `get-actor-run`, `get-dataset-items`, `get-key-value-store-record` and `abort-actor-run`.

### `talcoe--government-bids-search-api` (Government Bids, RFP & Contracts Search API)

Sends one HTTP GET to a search index of open bids built each night from every source the Actor reads. It answers at once and starts no run.

It takes `path` (required), `query` (an object of query parameters) and `method` (always `GET`).

| Path | What it returns | Cost |
|---|---|---|
| `/search` | Matching bids | Per bid returned; nothing when no bid matches |
| `/bids/{id}` | One full bid. The id holds a colon, such as `sam:2c8dba20464448b7b30c5a532f0eccb2`; pass it as it is. | One bid |
| `/stats` | Open bid counts by state, source and buyer type | Free |

`/search` takes these query parameters.

| Name | Meaning |
|---|---|
| `q` | Search phrases separated by commas. A bid matches any phrase; a phrase matches when all its words appear. |
| `state` | Two letter codes separated by commas (`TX,CA`). |
| `source` | Source ids separated by commas (`sam,texas,bidnet`), from the list at the end of this file. |
| `agencyType` | `federal`, `state`, `county`, `city`, `school`, `authority` or `other`. |
| `naics` | NAICS prefixes separated by commas (`5617` matches `561720`). |
| `setAside` | Part of the set-aside text, case ignored (`small business`). |
| `postedWithinDays` | Posted in the last N days, 1 to 365. |
| `dueWithinDays` | Due in the next N days, 1 to 365. Bids with no due date drop out. |
| `hasDocumentFacts` | `true` keeps only bids whose documents have been read. |
| `sort` | `relevance` (default with `q`), `due` (soonest first, default without `q`) or `posted` (newest first). |
| `limit` | 1 to 50, default 10. Fifty full bids is about 90 KB of text, so ask for 25 or fewer at a time in a chat. |
| `offset` | For the next page, pass the `nextOffset` from the last answer. It is null on the last page. |

The tool answer wraps the HTTP response, with the HTTP status in `status` and the JSON text in `body`. The body of `/search` holds `total`, `count`, `offset`, `limit`, `nextOffset`, `index` (`count`, `updatedAt`, `sweepAt`) and `bids`. A bid has `id`, `source`, `title`, `agency`, `agencyType`, `state`, `city`, `postedDate`, `dueDate`, `noticeType`, `solicitationNumber`, `category`, `naics`, `setAside`, `description`, `documents`, `url`, `firstSeen`, `lastSeen`, and `documentFacts` when its documents were read. Buyer contacts are not in the index. An HTTP 400 body says what to send instead.

### `talcoe--us-government-bids-rfps` (Government Bids, RFP & Contracts Scraper)

Starts a run that reads the portals live. All inputs are optional.

| Input | Default | Meaning |
|---|---|---|
| `keywords` | none | Words or phrases to match in the title or description. |
| `states` | all | Two letter state codes. |
| `sources` | all | Source ids from the list below. State portals run only when their state is wanted or no state is given. |
| `postedWithinDays` | 30 | Bids published in the last N days. `0` means every open bid. |
| `includeClosed` | false | Also return bids whose due date has passed. |
| `includeDetails` | true | Open each bid page for the full description, buyer contact and document links. Slower. Turn it off for a quick list. |
| `includeDocumentFacts` | false | Adds scope, bonds, insurance, licenses and set-aside read from the bid documents, each with the sentence it came from, where those documents have been read. No extra charge. |
| `includeBrief` | false | Adds a brief: whether the notice can be priced today or is an early notice, one sentence on what the buyer wants, and past federal awards for this kind of work (count, low, median and high price, top winners). No extra charge. |
| `maxResults` | 500 | Stops after this many unique bids. Always set it: it caps the bill. |
| `onlyNew` | false | Return only bids this saved search has not returned before (see the `watch-new-bids` skill). |
| `monitorName` | `default` | Name of the saved search used with `onlyNew`, such as `roofing-texas`. |
| `waitSecs` | 30 | Seconds the tool waits for the run, 0 to 45. |

The tool answer has `runId`, `status`, `statusMessage`, `storages.datasets.default.id`, `storages.keyValueStores.default.id`, `summary` and `nextStep`. Read the bids with `get-dataset-items` and the run report with `get-key-value-store-record`, key `SUMMARY` (`pushed`, `duplicate`, `filtered`, `alreadySent`, `sources`, `limitReached`, `onlyNew`, and `stoppedForTime` when the run stopped early for its time limit). A bid has the same fields as in the Search API, plus `contact` and `scrapedAt`.

How long a run takes: one state portal with details off, about 20 seconds. One state across every source, about 4 to 10 minutes. Every state and every source, up to 45 minutes. Bonfire portals are read one request at a time on purpose, so states with many Bonfire portals take longer.

## Source ids

`sam` (SAM.gov, federal), `bidnet` (BidNet Direct, state and local), `bonfire` (398 agency portals), `planetbids` (323 agencies, mostly California), `opengov`, `publicpurchase`, `civicplus` (city and county websites), `nyc`, `chicago`, `philly`, and state portals: `texas`, `northcarolina`, `illinois`, `massachusetts`, `florida`, `pennsylvania`, `georgia`, `oregonbuys`, `nevada`, `arkansas`, `ctsource`, `arizona`, `missouribuys`, `virginia`, `caleprocure`, `nyscr` (New York State Contract Reporter), `njstart`, `washington`, `southcarolina`, `kentucky`, `oklahoma`, `kansas`, `mississippi`, `nebraska`, `newhampshire`, `delaware`, `hawaii`, `alaska`, `iowa`, `michigan`, `indiana`, `wisconsin`, `louisiana`, `alabama`, `tennessee`.

## Connecting

The free server needs nothing. The paid server signs in to Apify in the browser; a free Apify account works and includes monthly usage credit.

| App | How to sign in to `gov-bids-apify` |
|---|---|
| Claude Code | Run `/mcp`, pick `gov-bids-apify`, choose Authenticate. |
| Hermes Agent | Add a `gov-bids-apify` entry under `mcp_servers` in `~/.hermes/config.yaml` with `url: "https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/government-bids-search-api"`, `auth: oauth` and `trust: untrusted` (the README has the snippet). Then run `hermes mcp login gov-bids-apify` in a terminal and allow access in the browser. |
| OpenAI Codex | `codex mcp login gov-bids-apify` |
| Gemini CLI | `/mcp auth gov-bids-apify` |
| Any other MCP client | Add the URL above as a remote (streamable HTTP) server with OAuth. |
