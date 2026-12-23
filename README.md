# Flight Status API: Aviationstack Plans and Pricing, What the Data Actually Covers, and When FlightAware AeroAPI or Cirium Is Worth Paying More For

Every vendor in this space sells "flight status," and no two of them sell it the same way. One bills per query, one wants a contract, one airline hands out its own data for free. If you're about to wire flight status into a booking flow, a dashboard, or a notification system, the pricing model matters more than the feature list — it's what decides whether the API is still affordable after your traffic doubles.

This article walks through Aviationstack (Apilayer's flight data product) the way I'd want it explained to me: real prices from the official plan pages, the endpoints you actually get, the fine print that trips people up at renewal time, and an honest comparison with FlightAware AeroAPI, Cirium, and the airline-run APIs — including the cases where those are the better pick.

**The short version:** Aviationstack is the flat-monthly-fee option. One API key, plain REST, JSON responses, real-time flight status alongside schedules, historical flights, routes, and lookup catalogs for airlines, airports, and aircraft. The docs say it's used by over 5,000 companies, and the free tier lets you prove it works for your case before paying anything. If that sounds like your kind of deal, 👉 [create a free Aviationstack API key and have your first real flight-status response on screen in about five minutes](https://apilayer.com?fpr=li-5f6bd9).

## Plans and prices, straight from the product page

| Plan | Monthly price | Requests included | Overage per extra request | What it unlocks |
| --- | --- | --- | --- | --- |
| Free | $0 | capped testing allowance | none — hard cap, no billing | real-time flights, HTTPS, catalog lookups |
| Starter | $49.99 | 10,000 | $0.019996 | + historical flights, commercial license, routes, schedules, future flights, autocomplete, standard support |
| Professional | $149.99 | 50,000 | $0.0119992 | + extended limits |
| Enterprise | $499.99 | 250,000 | $0.00799984 | highest allowance on the list |

- 👉 [Free plan — grab a key, test the /flights endpoint, decide later](https://apilayer.com?fpr=li-5f6bd9)
- 👉 [Starter — the $49.99 plan most solo developers and small products actually need](https://apilayer.com?fpr=li-5f6bd9)
- 👉 [Professional — for production apps that will regularly push past 15,000 requests a month](https://apilayer.com?fpr=li-5f6bd9)
- 👉 [Enterprise — 250,000 monthly requests for high-traffic platforms](https://apilayer.com?fpr=li-5f6bd9)

These are the list prices shown on the plan pages right now; longer billing periods can adjust the monthly figure at checkout, so glance at the checkout screen before committing.

## What you actually get

The core endpoint is `/v1/flights`. Call it without filters and you get real-time flights worldwide; the docs put the refresh lag at 30–60 seconds from source, which is comfortably good enough for status pages, support tools, and travel dashboards — just don't promise users second-by-second radar accuracy off the back of it.

Filtering is straightforward:


curl "https://api.aviationstack.com/v1/flights?access_key=YOUR_ACCESS_KEY&flight_iata=BA117"


Swap in `dep_iata=JFK` to pull everything departing a specific airport, or add `flight_date=` to reach into historical data. Beyond flights, the same key opens:

- `/flightsFuture` and `/flight_schedules` — future and scheduled flights
- `/routes` — airline route metadata
- `/airports`, `/airlines`, `/airplanes`, `/aircraft_types`, `/cities`, `/countries`, `/taxes` — reference catalogs

The catalogs are more useful than they sound. The airlines endpoint, for example, returns IATA/ICAO codes, callsign, fleet size, average fleet age, founding date, hub code, and country — enough to power dropdowns and identifier resolution without stitching together a second dataset. Attach `search=american` to any catalog endpoint and you get autocomplete suggestions out of the box.

Coverage figures from the official pages: 10,000+ airports, 13,000+ airlines, 19,000+ aircraft, 300+ aircraft types, 9,000+ cities, 250+ countries, and 500+ aviation tax zones.

## The fine print worth knowing before you subscribe

**The free plan is for personal use.** No commercial license, no historical flights, no schedules, no routes data. It's a genuine testing tier, not a free production plan — the moment your app has users, you want Starter.

**Overage is billed, and the entry rate isn't cheap.** Past your allowance, Starter requests cost about 2¢ each. Run 5,000 requests over your 10,000 cap and you've added roughly $100 to the month. That's the number to watch on a growing app.

**Historical data is a rolling window, not an archive.** The official FAQ describes global flight data for the last 12 months as a sliding window, including routes, times, airports, terminals, gates, and aircraft details. Great for recent-performance dashboards and customer-service investigations; not the tool for multiyear research.

**Localization costs you speed.** You can request translated responses with a `lang` parameter, but the docs warn it slows calls considerably and recommend combining it with tight filters. JSON is the only response format; JSONP callbacks are supported if you're still doing client-side integrations.

**There's a public status page** for the API, which tells you something about how the vendor thinks about uptime transparency.

## Picking a plan by the math

The break-evens are calculable from list prices, so do the arithmetic once and stop worrying:

- **Under 10,000 requests a month:** Starter covers you. Build and validate on Free first.
- **Starter → Professional:** at 15,000 monthly requests, Starter plus overage costs about $150 — the same as Professional flat. Past that point, upgrading is strictly cheaper. (10,000 + ($149.99 − $49.99) ÷ $0.019996 ≈ 15,000.)
- **Professional → Enterprise:** between 50,000 and about 79,000 requests, Professional plus overage wins; past roughly 79,000, Enterprise at $499.99 flat is the cheaper ride ($350 price gap ÷ $0.0119992 ≈ 29,000 extra requests).

If your volume sits past 250,000 a month, talk to the vendor about volume terms rather than stacking overage. 👉 [Compare the current plan pages and pick your tier here](https://apilayer.com?fpr=li-5f6bd9).

## How it stacks up against the alternatives — fairly

**FlightAware AeroAPI** bills per result set instead of a flat fee: $0.005 to look up a flight by ident, $0.050 per search result set, $0.010 for a live position, $0.012 for a track, $0.030 for a track-on-map image, $0.060 for a historical track, and $0.020 per pushed alert delivery. Its real differentiators are Foresight predictive technology and mature push alerting. If your product is alert-driven — you want to be told when a flight changes status, not poll for it — AeroAPI's model fits beautifully, and the predictive ETAs are genuinely hard to replicate. If your app polls constantly, per-query billing compounds fast and a flat Aviationstack plan usually lands cheaper. Neither is wrong; they reward different traffic shapes.

**Cirium's Flight Status API** (the lineage of the old FlightStats v2) goes deeper on operational detail: scheduled, estimated, and actual times, delay calculations, terminal, gate, and baggage carousel, plus full change histories via the `includeDeltas` option and responses in nine languages. Position data comes from FAA ASDI and global ADS-B receivers, with derived positions filling oceanic gaps. The catch is access structure: status by flight is available on pay-as-you-go, but status by airport or by route requires a contract plan. Choose Cirium when you're building airport- or airline-grade operations tooling and procurement paperwork is normal for you — for a two-developer product, it's heavy.

**Air France-KLM's Flight Status API** is the carriers' own joint service, the same source powering their passenger channels. The limitation is in the name: AF/KLM flights only. If your app exists to serve Air France and KLM itineraries, it's the most authoritative source you can get. For anything broader, it's too narrow.

**Flightradar24's API** sells its own tracking data in credits — worth a look if raw, tracking-centric data is the whole point of your product.

## Getting started, concretely

1. 👉 [Sign up through Apilayer and get your free Aviationstack access key](https://apilayer.com?fpr=li-5f6bd9) — no card needed for the free tier.
2. Hit `/v1/flights` with your key and a filter like `flight_iata=BA117`. You'll have a JSON payload with airline, departure and arrival airports, scheduled times, and live status fields.
3. Add `/airlines` with `search=` if you need identifier resolution or autocomplete in your UI.
4. When you're ready to ship, move to Starter for the commercial license and historical data — that's the step people forget, and it's the one that matters legally.

## Quick answers

**How fresh is the data?** Officially, updates arrive within 30–60 seconds of source. Treat that as near-real-time, not real-time telemetry.

**How far back does historical data go?** A rolling 12-month window, per the official FAQ.

**Can I use the free plan in a commercial app?** No — the commercial license starts at Starter.

**What happens when I exceed my quota?** On paid plans you're billed per extra request at your plan's overage rate; on the free plan there's no overage billing — you're capped.

If your project needs one predictable bill, broad endpoint coverage, and a zero-risk way to test with real data first, Aviationstack is the sensible default in this market — 👉 [start on the free plan and upgrade only when the traffic tells you to](https://apilayer.com?fpr=li-5f6bd9).
