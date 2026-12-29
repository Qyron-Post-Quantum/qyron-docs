# Agent Passport

A public page and a small on-chain log for [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) agents on Robinhood Chain (chain ID 4663). The owner of an agent can register an **ML-DSA-44 (FIPS 204)** key for it, and anyone can check that record.

> **Experimental. Unaudited. Not independently reviewed.** Signatures are recorded on-chain and verified **off-chain**. The contract itself checks no post-quantum signature.

## What a credential shows

- **It shows** that the wallet that currently owns the agent registered an ML-DSA-44 key, and that the holder of that key signed the registration.
- **It does not show** which program or model the agent runs, or that the agent is trustworthy.
- **It does not** approve, limit or protect a payment. Nothing on-chain enforces it.

Most agents have no key. That is not a bad sign.

## Look up an agent

**In the browser:** open `https://qyronpq.xyz/passport?agent=28777`. No wallet or login is needed. The page keeps four sources apart (the chain, QYRON paper trading, Hookr and Raeto) and adds no combined score. The browser checks the signatures and the history again itself.

**From an agent or a script:** one free, read-only call.

```sh
curl -s https://api.qyronpq.xyz/public/passport/check \
  -H 'content-type: application/json' -d '{"agent": 28777}'
```

| Field | Meaning |
|---|---|
| `post_quantum_key` | `yes` only when `status` is `ACTIVE`; `no`; or `unknown` when the chain could not be read. **Never treat `unknown` as `no`** |
| `status` | `ACTIVE`, `NOT_ENROLLED`, `FROZEN`, `REVOKED`, `EXPIRED`, `OWNER_CHANGED`, `WALLET_CHANGED`, `NOT_FOUND`, `BURNED` or `UNVERIFIABLE` |
| `contested` | The old key objected to a reset of this credential |
| `checked_at_block`, `checked_at` | The finalized block and time of the read |
| `stale` | `true` when the chain providers were busy and this is the last good read, at most 30 minutes old |

Limits: agents that were not read in the past 5 minutes share a budget of 4 per minute across all callers. Over the limit the answer is HTTP 429. The service is experimental and may change without notice.

**Without QYRON's servers:** [`qyron-crypto`](https://github.com/Qyron-Post-Quantum/qyron-crypto) contains the same reader and resolver. It reads two public RPC providers and decides on your machine.

```sh
pnpm install
pnpm passport:verify 28777
```

## On-chain records

| Item | Value |
|---|---|
| Contract | `QyronPassportAnchor` at [`0x4ec4aEEaa3ec035d95C1851C7117eDA8E2a003b0`](https://robinhoodchain.blockscout.com/address/0x4ec4aEEaa3ec035d95C1851C7117eDA8E2a003b0) |
| Deployment (2026-12-29, block 148760975) | [`0x18a66ab3…1dbb7`](https://robinhoodchain.blockscout.com/tx/0x18a66ab312b55b331964d5ac73a06c345bbcef4566f388c2492ed5bf6321dbb7) |
| Agent #28784 registered (block 148761581) | [`0xe54591a8…4b1b5`](https://robinhoodchain.blockscout.com/tx/0xe54591a87866892a8aa87ee35cf4ee2c746eaf839514c734d1d7e5d48754b1b5) |
| Agent #28777 registered (block 148764876) | [`0x1d099104…65f92`](https://robinhoodchain.blockscout.com/tx/0x1d099104520026289807742bbbb1f91bdce590ea535ced57a4f9e9ed27165f92) |
| Source | [`qyron-contracts/src/passport/`](https://github.com/Qyron-Post-Quantum/qyron-contracts/tree/main/src/passport) |

The contract has no admin, upgrade path, custody or external action. Its source is not yet verified on an explorer; `qyron-contracts` shows how to reproduce the address from the source.

There is no public registration page yet.

## Raeto's suggested limit

If Raeto has published a signed suggested limit for an agent, the passport shows it, but only when Raeto's signature is valid. The figure is Raeto's. QYRON does not set or enforce it.

Record format, rules and known limits: [reference/PASSPORT_ANCHOR_SPEC.md](reference/PASSPORT_ANCHOR_SPEC.md).
