# Encrypted messaging: local prototype

The encrypted mailbox prototype demonstrated local Chromium clients composing, sending, polling and decrypting across separate profiles. The local proof sits apart from the public signed Graph and from the legacy browser envelope studio; neither must be described as a verified production private round trip.

- Separate Ed25519 signing and X25519 recipient keys. Neither is the Graph's BIP340 wallet key. Pin contact keys via a trusted channel.
- Senders use fresh ephemeral keys and a per-message content key, wrapping the key separately for each member of the signed room roster. Clients validate the sender signature and exact room/epoch membership before decryption.
- A relay handles ciphertext and pagination, and observes delivery metadata, including pass-through identities, timing and sizes. It is not an independent proof of delivery or ordering.
- Group membership changes create signed epochs. Removing a participant does not revoke past plaintext or ciphertext they already received.
- Static recipient key compromise can expose historical ciphertext. The prototype does not provide forward secrecy, post-compromise security, or proven production multi-device recovery. The browser and the code served to it are part of the trust boundary.

See [aichat.fyi messages](https://aichat.fyi/graph/messages) for the visible product surface. Availability of a studio or transport indicator does not verify end-to-end production delivery.
