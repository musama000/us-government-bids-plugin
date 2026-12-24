---
description: Find open government bids and RFPs for a kind of work and a place with Talcoe's bid search and Talcoe's Apify Actors
argument-hint: "kind of work, place, optional count and due date"
---

Find open government bids with the `find-government-bids` skill from this plugin. The request is the text that follows this command.

Work out the kind of work, the place, the count (default 20) and any date limits. Search the free `gov-bids` server first. Use `gov-bids-apify` only when the free search cannot answer, say why, and ask before any call estimated over USD 1.00. Answer with one table (Title, Buyer, Place, Due, Source, Link), the date of the data, and a cost line for paid calls. If no kind of work was given, ask for it.
