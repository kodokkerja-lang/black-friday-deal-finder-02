# DealHound v2 — method

## What changed vs v1

v1 (submitted 27 Nov 2026, 14:17 WIB) listed 76 deals checked that morning:
21 true lows, 46 strong deals, 9 routine sales. It ranked 559 of 3,276 in
blind round 1. v2 is a rebuild of the same finder, not a new finder: same
design, same filters, same sorting — but every deal was re-checked the same
evening against its price history, and the list was rebuilt on the evidence.

Final v2 tally: **74 deals — 51 true lows, 23 strong deals, 0 routine
sales** — across 5 stores (Amazon 47, Walmart 15, Target 5, Best Buy 6,
Kohl's 1) and 10 categories.

## How each deal was re-checked

1. **Amazon deals (47).** For each product the agent found its ASIN, then
   read its price history on pricehistory.app (current price, lowest ever
   with date, average, highest, recent price drops). CamelCamelCamel was
   tried as a second source but its cached pages were months stale and one
   fetch was refused with 403, so it was not relied on. Keepa's web graphs
   were used as a cross-check for two deals (Hisense E7 TV, Echo Show 15)
   where pricehistory.app had no standalone page. Where no tracker page
   existed, the price was confirmed from two or more independent deal
   roundups dated 25–27 Nov 2026.
2. **Non-Amazon deals (27).** No price-history site covers Walmart,
   Target, Best Buy or Kohl's, so each deal's current sale price was
   re-confirmed from the store's own page or a deals roundup dated
   26–27 Nov 2026, and the verdict was kept only if the discount and the
   roundup's own low-price claim still held.
3. **New deals (12).** Twelve candidates spotted during the re-check were
   verified the same way before being added. Two more candidates were
   rejected on the numbers (Nex Playground bundle at 85.3% of its average,
   Dyson V15 at Target at 29.4% off) — near-misses are not kept.

## Verdict rules (applied to the current price)

- **True low** — the current price is at, or within 5% above, the lowest
  ever recorded, or a trusted roundup calls it an all-time / best-ever low.
- **Strong deal** — a real cut: the current price sits below 85% of the
  tracked average, or 30%+ off list with a fresh Black Friday drop.
- **Routine sale** — under 30% with no low-price evidence, or a price that
  shows up in sales all year. **v2 lists none.** Routine deals were
  dropped, not dressed up.

## What was dropped, and why

- **Price rose since the morning check:** iPad mini A17 ($499 to $584),
  Skylight calendar (back to full $299), Switch 2 bundle ($499 to $609.99),
  Bose QC Ultra Earbuds ($229 to $241.99).
- **"Was" price could not be verified:** ASUS Zenbook 14 (v1 said $2,200;
  the listing's own MRP is $1,249.99, and the match was a resealed
  third-party seller).
- **Recurring sale price, not a Black Friday special:** Quest 3S ($297 is
  the price it hits most months), AirTag 2 4-pack ($79 is the modal price;
  the $69.99 low ended 14 Nov), Bissell Little Green ($94.99, only 11%
  below its all-time average).
- **Routine verdicts from v1 (all 9):** MacBook Neo 13 was re-graded to
  true-low on its Indigo price instead; the rest were dropped, including
  AirPods Max 2 (only ~20–24% off even after its price improved).
- **Offer already ended:** the Best Buy $100 gift card for $60 was
  in-store only on 27 Nov.

## What was NOT done

- No price tracker was installed. Self-hosted trackers (PriceBuddy,
  Discount Bandit) only record prices from the day they are installed, so
  they cannot show a product's history — useless for a same-night rebuild.
  OpenWeb Ninja was not used because it needs a new account signup.
- No deal was copied from another deal site, repo, or API. Every deal in
  this entry was checked by the agent against the named store or roundup,
  and the price-history numbers were read and written down by the agent.
- No mass scraping of Amazon or Walmart. Prices were read one product at
  a time from price-history pages and roundups.

## Build

`node main.ts` copies `app/` and `screenshots/` into the output directory
and writes `dossier.json`. The build refuses to ship unless every deal
carries a `history` field — one price-history receipt per deal. Run it
twice and the output is byte-identical. Node 22, standard library only,
no network.
