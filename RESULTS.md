# Verification results

These are historical development results, not current network telemetry or an independent security audit.

The network as it is now, every number with the public address it came from and what none of them shows: [RECEIPTS.md](https://github.com/staccDOTsol/qwencoin/blob/main/RECEIPTS.md) (`python3 tools/receipts.py` in the repository prints today's).

| Area | Recorded result | Scope |
| --- | --- | --- |
| Compiled SHA-256 | 20,000 random messages matched Python's hashlib in the recorded harness. | Digest conformance, not chat mining throughput. |
| Node hashing | 1,506 Rust digests matched the reference, including tagged hash, HMAC, and signing-related vectors. | The tested binary paths, not all upstream suites. |
| Checkpoint merge | The 0.8B merge was checked end to end using CPU reference kernels. | Larger merges and other kernels have their own evidence requirements. |
| Chain and Graph | Multi-node runs covered syncing from genesis and signed graph actions. | Early-chain and later QWork fixtures are separate; process count does not prove independent operators. |
| FUN | The QWEN issuance leg was exercised on a private test network in the original test report. | Does not establish funded dual-curve production settlement. |
| Exchange | Local tests demonstrated signed order matching, partial fills and replay; two disposable regtest chains demonstrated paired claims and paired refunds. | Not mainnet custody, liquidity, or an activated consensus rule. |

Benchmark and release evidence should state checkpoint, runtime, hardware and workload, separate measured results from modelled estimates, and identify which network was tested. A verified signature proves which key signed; it does not establish a distinct human operator.
