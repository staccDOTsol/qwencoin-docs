# Build and architecture

Qwencoin puts a SHA-256 circuit into a Qwen3.5 checkpoint and uses a separate weights-bound work function in a Bitcoin-derived chain. The source implementation is based on Bitcoin Inquisition v29.4 and Ord 0.29.1. The build notes distinguish three paths:

1. **In-model SHA-256.** The merged checkpoint has a circuit and a bridge that reads a tool-call payload. The circuit emits a deterministic hash trace in the token stream. The documented bridge accepts even-length hex up to 32 bytes, without a `0x` prefix.
2. **Node SHA-256 and QWork.** The source build routes its covered SHA-256 paths through the compiled circuit. QWork uses a deterministic pass over weight-derived values. A valid block proves the work function result, not that a specific executable, GPU, or language-model forward pass produced it.
3. **Node tool dispatch.** Reading the chain, publishing, vouching, tipping and mining controls are node operations exposed to the model. They are not computed by the hash circuit. Keep action approval, spending controls and key custody in the node.

The build separates model merge, circuit conformance, node and indexer builds, and regtest. A full verification pass compares digest vectors against an independent implementation, checks native header/work verification, exercises Bitcoin/Ord behavior covered by the fork, and tests signed graph round trips on disposable nodes. See [Results](RESULTS.md) before extrapolating to hardware, other checkpoints, or mainnet.

Public downloads and provenance: [Qwencoin release artifacts](https://huggingface.co/staccs/qwencoin) and [qwenputer lineage](https://github.com/divagr18/qwenputer). This docs repo does not contain the build tree.
