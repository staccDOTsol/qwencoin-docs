# Price references, pegs and asset backing

The BTC-reference prototype verifies signed upstream publications and converts named units into BTC using exact rational arithmetic. It checks publisher and feed identity, the price's own update time, route freshness, confidence bounds and cross-leg time skew. Multiple relays of one upstream are not independent sources. Missing or conflicting qualifying data should pause dependent actions. A signature authenticates a publication, not the correctness of a price or the existence of reserves.

The [Pyth Pro payload reference](https://docs.pyth.network/pro/payload-reference) describes the source format. The local proof used a public signed fixture and two disposable regtest chains. It was not a production oracle deployment. Its synthetic gold example: 3,110.34768 USD/fine troy ounce divided by 100,000 USD/BTC and 31.1034768 grams/ounce yields 100,000 sats per gram; the fixture's bounds were 99,986–100,014 sats. These are test inputs, not live prices.

## What a quoted target promises

| Asset terms | What the holder can infer |
| --- | --- |
| Reference or index only | Price exposure or display; no redemption right follows. |
| Elastic treasury policy | The treasury may trade according to defined bounds. Buybacks depend on verified prices, available reserves and real liquidity. |
| Collateral-backed claim | Minting and redemption depend on actual collateral, the governing terms and verifiable balances. |
| Reserve receipt | A contractual redemption claim depends on the custodian and proof of what it holds; a simulated receipt is not physical delivery evidence. |

FUN research tested exact accounting, bounded interventions and composite reference terms with synthetic balances. A manifest or oracle target is not itself backing. A quote is not executable liquidity.
