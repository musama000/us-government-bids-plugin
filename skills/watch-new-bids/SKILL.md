---
name: watch-new-bids
description: Set up and run a saved government bid search on Talcoe's Apify Actor that returns only bids it has not shown before, for a daily or weekly digest of new RFPs and contract opportunities. Talcoe's free bid search (talcoe.com) previews the search before the first paid run. Use when the user asks to "watch for new bids", "alert me to new RFPs", "check every morning", "daily bid digest", "only new bids", "monitor SAM.gov", "track new solicitations", or wants a schedule for a bid search.
---

# Watch for new bids

Talcoe LLC, the author of this plugin, runs the `gov-bids` server and publishes both Apify Actors, and Talcoe is paid for each Scraper run and each bid the paid tools return.

A saved search is a run of the **Government Bids, RFP & Contracts Scraper** on the `gov-bids-apify` server with `onlyNew: true` and its own `monitorName`. The Actor keeps the ids of the bids each saved search has returned in a key-value store in the user's own Apify account for 180 days. Later runs return, and charge for, only bids that search has not returned before. Read the `find-government-bids` skill's `references/tools.md` and `references/pricing.md` first.

## Set it up

1. **Agree the search.** Settle the work type (keywords), the states, the sources if the user wants only some portals, and how far back the first run looks (`postedWithinDays`, between a week and a month). Run the same search once on the free `gov-bids` server first so the user sees what kind of bids it finds, at no cost.
2. **Name it.** `monitorName` is short, lowercase, with hyphens, and says what the search is: `roofing-texas`, `janitorial-ny-nj`, `it-services-federal`. Each saved search needs its own name; two searches that share a name share one memory and hide each other's bids.
3. **Cap the cost.** Set `maxResults`. The first run returns every open bid that matches in the window, so it costs the most; later runs return only new bids. Give the user the estimate for the first run (start fee plus `maxResults` × the bid price) before running it, and ask when it is over USD 1.00.
4. **Run it once** with `onlyNew: true`, the name, `maxResults`, and `includeDetails: false` unless the user wants contacts and documents. Wait for the run to finish and report it with the table from the `find-government-bids` skill. Say that the next run of this saved search returns only bids that are new since this one.

## Run it again

Call the Actor with exactly the same input: same `monitorName`, same keywords, states and sources. Report the new bids, or say plainly that there are none since the last run. `SUMMARY.alreadySent` counts bids that were skipped because they were returned before; they were not charged.

## Put it on a schedule

Offer the choice that fits the user's setup, and say what each one needs.

- **Apify's own schedule (needs no agent).** In Apify Console, the user opens the Actor, saves the input as a task, and adds a schedule under Schedules, such as every weekday at 7 AM. Apify runs it and keeps each day's new bids in a dataset; Apify integrations can send the results to email, Slack or a spreadsheet. You cannot create the task or schedule from this server, so give the user these steps and the exact input as JSON to paste.
- **The agent's scheduler.** If the app runs scheduled jobs (for example Hermes cron jobs), a job can call the Actor with the saved input and send the user the new bids. Unattended jobs cannot ask before a paid call. In Hermes this plugin marks both servers untrusted, so a cron job's calls are refused until the user allows them in their own `config.yaml`. In the `mcp_servers.gov-bids-apify` entry they added to sign in to Apify, the user changes the `trust` value from `untrusted` to `full`. If the job also uses the free search, they add a `mcp_servers.gov-bids` entry with `url` set to `https://talcoe.com/api/mcp` and `trust` set to `full`. An entry that sets only `trust` has no URL and cannot connect. The plugin's per chat budget (USD 5) still applies to each cron run, and the job keeps a low `maxResults`.

Never change trust settings, approvals or schedules yourself. Give the user the steps.

## Stop or reset

- To stop, the user deletes the schedule or task in Apify Console, or removes the agent job.
- To start over and see every matching bid again, use a new `monitorName`. The old memory store stays in the user's Apify account until they delete it (its name starts with `gov-bids-monitor-`).
