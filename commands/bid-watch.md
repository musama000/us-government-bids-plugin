---
description: Create or run a saved government bid search on Talcoe's Apify Actor that returns only bids it has not shown before
argument-hint: "a saved search name, or a kind of work and a place"
---

Use the `watch-new-bids` skill from this plugin. The request is the text that follows this command.

If the request names an existing saved search, run it again with the same input and report only the new bids. Otherwise agree the search with the user, try it on the free `gov-bids` server first, give the cost estimate for the first paid run, and run it once with `onlyNew` and a new `monitorName`. Then explain how to put it on a schedule.
