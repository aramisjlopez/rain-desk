<p align="center"><a href="assets/rain-desk.webp"><picture><source media="(max-width: 620px)" srcset="assets/rain-desk-phone.webp" width="100%"><img src="assets/rain-desk.webp" width="100%" alt="The dashboard on December 24, 2026. On the left, every city with a rainfall market for the next day. In the middle, live radar over New York and a chart of Kalshi's price. On the right, the New York market in detail, with 2.49 inches in the gauge so far today."></picture></a></p>

# Rain Desk

**Every rainfall market on Kalshi, beside the weather that decides it.** It's a live dashboard that runs on my own computer. It only reads. There's no code in it that could place a trade.

The picture shows December 24, 2026, with a storm over New York and 2.49 inches already in the Central Park gauge.

## What's on the screen

<p align="center"
><a href="assets/list-phone.webp"><picture><source media="(max-width: 620px)" srcset="assets/list-phone.webp" width="100%"><img src="assets/list.webp" width="50%" align="top" alt="The list of cities. Each row has an orange dot for the model's chance of rain and a blue tick for Kalshi's price."></picture></a
><a href="assets/one-market-phone.webp"><picture><source media="(max-width: 620px)" srcset="assets/one-market-phone.webp" width="100%"><img src="assets/one-market.webp" width="50%" align="top" alt="One market up close: will it rain in New York City on December 25? The model says 88%, Kalshi says 99.5 cents, and bars show what each forecast adds."></picture></a
></p>

- **The list** has every open market. The orange dot is the model's chance of rain, and the blue tick is Kalshi's price.
- **The map** has live radar, the weather stations nearby, and the official gauge each market is settled on.
- **One market** opens up to show the rain in the gauge so far, what each forecast says and how they add up.
- **The charts** follow the price, the chance of rain hour by hour, and how much is on the way.

## Where the numbers come from

| Source | What it gives | How fresh |
|---|---|---|
| Kalshi | Prices, order books and trades | Under a second |
| 52 settlement gauges | The only rain that counts | 1 to 5 minutes after each report |
| NOAA radar | Rainfall on a 1 km grid, every 2 minutes | 4 to 6 minutes |
| 2,020 weather stations | Where it's raining right now | Up to an hour |
| 122 forecast runs | Three weather models: GEFS, ECMWF and ICON | Every 4 hours |
| National Weather Service | Hourly rain chances for the week | Every 2 hours |

## What I learned building it

- **A full answer can be a cut-off one.** The aviation weather service sends 400 reports at most and doesn't say when it has dropped the rest. San Diego looked dry until I caught that.
- **A 12-hour rain chance is just its wettest hour.** I compared 40 of the Weather Service's 12-hour chances with their hourly ones, and all 40 were simply the highest hour.
- **Rain only counts in the gauge.** A downpour across town settles nothing.

## Is its forecast any good?

I don't know yet. Every ten minutes it logs its own number next to Kalshi's, and it scores both once a market settles. Until a few hundred have settled, its forecast is unproven.

## Under the hood

- Node.js, with Leaflet for the map and Lightweight Charts for the prices
- 110 automated tests
- It reads the raw radar pictures pixel by pixel to see whether rain has reached a gauge

The code is private. Nothing here is financial advice.
