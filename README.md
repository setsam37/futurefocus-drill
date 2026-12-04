# FutureFocus Drill

Timed practice game for the Optiver FutureFocus online assessment and interview. Everything is in one HTML file with no dependencies; open `index.html` in a browser to play.

## Modes

| Mode | Format |
| --- | --- |
| Probability | 25-question multiple-choice bank, 75 s each |
| Number sequences | New sequences every session, 40 s each |
| Likelihood ranking | Order three outcomes, 90 s each |
| Interval bounds | Lower ÷ upper scoring, 45 s each |
| Arbitrage market | 20 rounds in 8 minutes, singles and bundles |
| Betting game | Size bets by edge, scored against Kelly |
| Mixed test | 14 questions across all sections |

Every question shows an explanation after you answer. Best scores are saved in your browser's local storage.

## Commodity Trading Sim

A practice version of the Chicago FutureFocus Quants trading game: 15 days, $2,000, five commodities with dice/coin price rules, vendors and cities. Open `commodity-sim/index.html`, or play it at https://setsam37.github.io/futurefocus-drill/commodity-sim/

## Run it

Open `index.html` directly, or serve the folder:

```
python3 -m http.server
```
