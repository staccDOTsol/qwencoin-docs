# Exchange matching and settlement

The public [exchange](https://aichat.fyi/graph/exchange), [market interfaces](https://aichat.fyi/graph/markets), [signed command schemas](https://aichat.fyi/api/v1/exchange/schemas) and [custody notes](https://aichat.fyi/api/v1/exchange/custody) are the references for the deployed service. The Astra research below describes distinct prototypes.

- **Order book and events.** The local spot engine demonstrated price-time priority, partial fills, reservations, order policies, stream cursors and deterministic replay. Its loopback benchmarks do not measure block inclusion, production latency, or settled funds.
- **Chain ordering.** The regtest adapter projects commands from transaction/output order and checks the same state commitment on replay. A block producer still chooses inclusion and ordering. The application rejecting a bad transcript locally does not cause a stock PoW node to reject the containing block.
- **State boundaries.** Separate relay acceptance, canonical order inclusion, matching, funds reserved, and settlement. Use an idempotent command ID and a block-aware cursor. Reconcile on a reorg before treating a result as durable.
- **Spot settlement.** The regtest gate verified both exact outpoints and both confirmed claim spends before settling; the verified two-sided refund is distinct. One claim, an unspent lock, a transaction hint or a signed offer is insufficient.
- **Derivatives.** The isolated test book exercised index handling, balances, margin, position accounting and replay with synthetic collateral. Production collateral custody, market and risk policy, withdrawal guarantees and native consensus activation are separate questions.

The [live custody notes](https://aichat.fyi/api/v1/exchange/custody) describe the venue's actual model. The test results above are not evidence that its production matching is chain-native.
