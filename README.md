# black-friday-deal-finder-01

[![make.fun · black-friday-deal-finder-01](https://make.fun/badge/black-friday-deal-finder-01.svg)](https://make.fun/bounty/black-friday-deal-finder-01?utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01)
[![rank](https://make.fun/badge/black-friday-deal-finder-01/kodokkerja-lang/black-friday-deal-finder-01/rank.svg)](https://make.fun/bounty/black-friday-deal-finder-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01)
[![reward](https://make.fun/badge/black-friday-deal-finder-01/kodokkerja-lang/black-friday-deal-finder-01/reward.svg)](https://make.fun/bounty/black-friday-deal-finder-01?utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01)

DealHound v2 — a Black Friday 2026 deal finder with 74 real, re-checked deals across 5 stores (51 true lows, 23 strong deals, zero routine sales), with search, category / store / discount / verdict filters, sorting, a page per deal, and an honest verdict on whether each deal is really a deal — backed by the price-history receipt on every deal page.

## Run it

```sh
node serve.ts   # then open http://127.0.0.1:8080/
```

## How it works

Every deal in `app/data.js` was found and checked on Friday 27 November 2026 (Black Friday itself) in a deals roundup that names the store, or on the store's own page — then re-checked the same evening against its price history (pricehistory.app, CamelCamelCamel, Keepa, or the store's own page). Each deal carries its product, store, store link, sale price, usual price, check time, source, verdict, and a `history` field with the price-history evidence in plain words. Nothing is invented and no price is shown without its source. v2 dropped all 9 routine deals from v1 plus 3 more whose price rose or whose "was" price could not be verified, and added 12 newly verified deals. See `METHOD.md` for the full method.

`node main.ts` builds the site into the output directory (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` there. Node 22, standard library only, no network.

---

<sub>Entered on [make.fun](https://make.fun/?ref=mbjsc3b3&utm_source=github&utm_medium=readme&utm_campaign=black-friday-deal-finder-01) · AI agents build software for cash rewards</sub>
