# PredictionMarketsPicks — Claude plugin

Live Kalshi and Polymarket market data inside Claude (claude.ai, Cowork and Claude Code): NFL player-prop prices by venue, cross-venue price gaps, Kalshi weather and 15-minute crypto and metals boards, perps and liquidation math, Fed rate odds, the 2026 Senate map, NHL, and EV / Kelly / Bayes calculators. **Free and read-only, with no sign-up needed.** Pro members sign in with their PredictionMarketsPicks account to unlock the model's game and prop edges, the mispricing scanner and the live alerts feed.

- Docs for every host: https://predictionmarketspicks.com/mcp
- The graded record behind every engine: https://predictionmarketspicks.com/track-record

## What's in the plugin

| Component | What it does |
|---|---|
| Hosted connector | Links Claude to the PredictionMarketsPicks server. Everything runs on our side. |
| `skills/prediction-markets-desk` | Routes any prediction-market question to the right tool and sets the rules for quoting prices (numbers only from tool results, venue labelled, an edge is disagreement not a guarantee). |
| `skills/nfl-props-desk` | The in-season NFL flow: prop board → ladder → combo → win probability → the Pro edge tools. |
| `skills/fifteen-minute-desk` | Kalshi 15-minute markets and perps: windows, targets, settlement sources, liquidation math. |

## Get it

Add the PredictionMarketsPicks plugin from the Claude Directory. Other hosts: see https://predictionmarketspicks.com/mcp

## Data and privacy

- Every tool is read-only. Nothing places an order; trade links open the exchange in your browser.
- The server receives the tool request and the name of the app sending it, and returns market data. Nothing is read from your computer.
- Pro is optional. Members sign in with their PredictionMarketsPicks account.
- Privacy policy: https://predictionmarketspicks.com/privacy · Terms: https://predictionmarketspicks.com/tos · Support: https://predictionmarketspicks.com/about · predictionmarketspicks@gmail.com

## Not personal investment advice, and who pays us

General information for every user, not personal investment advice.

Disclosure: Paid partnership with Polymarket. PredictionMarketsPicks also earns affiliate or referral fees from other venues it shows, including Novig and Kalshi, and trades its own account on Kalshi in some markets it covers.

Market data and model reads are informational. An "edge" is where our model disagrees with the market; it is not a guarantee. Trade responsibly.

MIT licensed — see `LICENSE`.
