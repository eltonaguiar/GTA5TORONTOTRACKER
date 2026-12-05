# GTA Toronto Console Tracker

> **STATUS — no longer active.** The automated stock-monitor workflow
> (`.github/workflows/stock-monitor.yml`) has been **disabled**, so the live tables
> below are **stale** and will not refresh. You are welcome to **fork** this repo
> and re-enable / adapt the workflows to run your own tracker.

In-stock check for **Xbox Series X / S** and **PlayStation 5** for **downtown Toronto / GTA** (delivery or pickup near M5G).

- **Verified** rows = read in a real browser (Amazon) or scraped from the product page's embedded stock table (Canada Computers).
- **Unverified** rows = retailer blocks automated browsers → a human must confirm (link/phone given).
- All times **EST**. This file was auto-updated by `.github/workflows/stock-monitor.yml` (workflow now disabled).

_Last auto-check (Canada Computers): **2026-12-05 06:05 EST**._

## ✅ IN STOCK NOW — auto-checked this run

_4 in-stock listing(s) shown; **11 out-of-stock listing(s) hidden** (we only list consoles you can actually buy). Checked 2026-12-05 06:05 EST._

_Fetched **2026-12-05 06:05 EST** from first-party JSON APIs: Best Buy `ecomm-api` and Staples product-page JSON-LD and Walmart category/search `__NEXT_DATA__`. `sellerId: bbyca` = Best Buy's own stock, not a marketplace reseller._

| Console | Price | Status | Where | Link | Checked (EST) |
|---|---|---|---|---|---|
| PlayStation Portal™ Remote Player for PS5® Console - Midnight Black | $319.96 | ✅ InStock | Walmart Canada | https://www.walmart.ca/en/ip/PlayStation-Portal-Remote-Player-for-PS5-Console-Midnight-Black/2DNWFOY27GU1?classType=REGULAR&athbdg=L3017 | 2026-12-05 06:05 EST |
| PlayStation 5 Slim Console + PlayStation 5 DualSense Wireless Controller Starlight Blue - Includes PS5 Console | $1,484.99 | ✅ InStock | Walmart Canada (marketplace: AlwaysTech) | https://www.walmart.ca/en/ip/PlayStation-5-Slim-Console-DualSense-Wireless-Controller-Starlight-Blue-Includes-PS5-16GB-RAM-1TB-SSD-Custom-Integrated-I-O-Up-120fps-120Hz/4ZM1MOQLDU9V?classType=REGULAR | 2026-12-05 06:05 EST |
| PlayStation 5 Slim Console + PlayStation 5 DualSense Wireless Controller Galactic Purple - Includes PS5 Consol | $1,494.99 | ✅ InStock | Walmart Canada (marketplace: AlwaysTech) | https://www.walmart.ca/en/ip/PlayStation-5-Slim-Console-PlayStation-5-DualSense-Wireless-Controller-Galactic-Purple-Includes-PS5-Console-DualSense-Controller/3S30L2L66I14?classType=REGULAR | 2026-12-05 06:05 EST |
| Sony - PlayStation 5 (PS5) Disc Console Slim - White (Refurbished) | $1,899.00 | ✅ InStock | Walmart Canada (marketplace: BuySmart) — refurbished | https://www.walmart.ca/en/ip/Sony-PlayStation-5-PS5-Disc-Console-Slim-White-Refurbished/5Y925C8NIFHG?classType=REGULAR&athbdg=L1103 | 2026-12-05 06:05 EST |

## AVAILABLE NOW — user-reported, API-confirmed this run

_None: the user-reported PS5 listings are currently **SoldOutOnline** in the Best Buy API, so they are hidden._

## Table 1 — VERIFIED

| Console | Price | Status | Where / delivery to downtown (M5G) | Link | Last updated (EST) |
|---|---|---|---|---|---|
| Xbox Series X 1TB | $1,299.50 | ✅ In Stock | Amazon.ca — FREE delivery Nov 26–27 | https://www.amazon.ca/dp/B0BMXVWSD6 | 2026-11-20 16:20 |
| Xbox Series S 512GB | $649.96 | ✅ In stock (Add to Cart) | Amazon.ca — delivery Sat Dec 5 | https://www.amazon.ca/dp/B0FLL9VRL5 | 2026-11-20 16:20 |
| PS5 Digital Edition (Slim) | $1,099.99 | ✅ "Only 4 left in stock" | Amazon.ca — delivery Nov 26–27 | https://www.amazon.ca/dp/B0CL7NKBBL | 2026-11-20 16:20 |

**How to read it:** a Canada Computers row turns ✅ the moment the store page shows an online or in-store quantity > 0. Toronto Downtown = 312 Yonge St; GTA stores (Markham, etc.) count too.

## Table 2 — UNVERIFIED (site blocks bots — manual check required)

| Retailer / Store | What to check | Why unverified | Link / phone | Last checked (EST) |
|---|---|---|---|---|
| Best Buy Canada | **NOW AUTO-VERIFIED** — see LIVE VERIFIED above | HTML is Akamai-walled, but the `ecomm-api` JSON endpoint answers 200 (verified 2026-11-24) | https://www.bestbuy.ca/en-ca/product/xbox-series-s-512gb-console/19422130 | auto |
| Best Buy Canada | PS5 Slim 1TB | `ecomm-api` reports online status directly | https://www.bestbuy.ca/en-ca/product/playstation-5-slim-1tb-console/19446111 | auto |
| EB Games / GameStop (267 Yonge St) | PS5 / Xbox store stock | Cloudflare; gamestop.ca does not resolve | https://www.ebgames.ca/ | 2026-11-20 16:00 |
| Walmart Canada | **NOW AUTO-VERIFIED** — see IN STOCK NOW above | category/search `__NEXT_DATA__` parsed with curl_cffi; seller field shown, marketplace rows labelled | https://www.walmart.ca/en/browse/video-games/playstation-5/10012_6000201024440 | auto |
| Staples | **NOW AUTO-VERIFIED** — see LIVE VERIFIED above | Shopify product-page JSON-LD `availability` (the `suggest.json` flag was stale and wrong) | https://www.staples.ca/search?query=playstation+5 | auto |
| Memory Express | Consoles | Cloudflare challenge | https://www.memoryexpress.com/ | 2026-11-20 16:00 |
| Gamerama (local) | Xbox/PS5 shelf stock | Phone verify | 2470 Yonge St — 416-487-8802 | 2026-11-20 16:00 |
| Queen East Appliance Centre (local) | Consoles | Phone verify | 1180 Queen St E — 416-463-6551 | 2026-11-20 16:00 |
| ReserveRoom.ca (local) | PS5/Xbox stock | Phone verify | +1 647-809-5721 | 2026-11-20 16:00 |
| Buy & Sell Kings (local) | New/used consoles | Phone verify | 2852 Danforth Ave — 647-348-1763 | 2026-11-20 16:00 |

## Notes
- Canada Computers "Toronto Downtown" = 312 Yonge Street, Toronto, ON M5B 1R4.
- Auto-monitor covers Canada Computers (server-rendered stock table). Amazon rows are a manual browser snapshot. Bot-walled retailers need a human.
- Run locally: `python scripts/check_stock.py` (install `curl_cffi`). Cron example: `*/30 * * * * cd /path/repo && python scripts/check_stock.py && git commit -am auto && git push`.
