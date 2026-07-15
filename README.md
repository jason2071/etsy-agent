# Niche Research Assistant

A **personal, read-only** tool that helps research Etsy niches before designing
digital products. This public page describes the app for Etsy API review; the
source code lives in a private repository.

## What it does

- Searches active Etsy listings for a keyword typed in plain language.
- Ranks results by **momentum** — favorites gained per day — to gauge demand.
- Summarizes the price range, median price, and the tags that recur in a niche.

## How it uses the Etsy API

- Calls the public `findAllListingsActive` endpoint **only**.
- **Read-only** — never writes, edits, or creates listings.
- No access to private data, sales figures, or other users' shops.
- Favorites are treated as a demand proxy, not sales.

## Who uses it

Just me — a small CLI + web tool for my own product research. Not commercial,
not a public-facing service.

---

_Built for the Etsy Open API v3._
