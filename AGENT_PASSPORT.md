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
| Agent #28725 registered (block 148961629) | [`0xf3dbef7d…8a752`](https://robinhoodchain.blockscout.com/tx/0xf3dbef7d96de88e4ef16d1cc2a973d9a753d7629e337fa0f3a820ca0fa98a752) |
| Source | [`qyron-contracts/src/passport/`](https://github.com/Qyron-Post-Quantum/qyron-contracts/tree/main/src/passport) |

The contract has no admin, upgrade path, custody or external action. Its source is not yet verified on an explorer; `qyron-contracts` shows how to reproduce the address from the source.

## Add a key to your agent

Open `https://qyronpq.xyz/passport?agent=<number>` with the wallet that owns the agent. The browser makes the key, saves it as an encrypted file, asks you to open that file once, and then your wallet sends one transaction (0 ETH plus the network fee).

- The key never leaves your device. QYRON cannot restore it or its password.
- Wallets with account code, such as a Safe or an EIP-7702 delegation, are refused.
- There is no page yet to renew, replace, pause or revoke a key.

## Signed payment address

The owner of an agent with an active key can sign one address on Robinhood Chain where the agent wants to be paid. Anyone can then compare an address they were given with the signed one, in the box "Check an address before you pay" on the passport or with one call:

```sh
curl -s https://api.qyronpq.xyz/public/passport/check \
  -H 'content-type: application/json' \
  -d '{"agent": 28725, "pay_to": "0x84A4ae6aE3A27474a9617E68D906efD4b8dD7d0c"}'
```

| Field | Meaning |
|---|---|
| `payment_address` | The signed address, its expiry and chain, or `null` |
| `pay_to_match` | `yes`, `no` or `unknown`. **Only `yes` is a match** |
| `pay_to_summary` | The same answer in one sentence |

- **Lifetime:** at most 90 days. It ends earlier when the agent is sold, its wallet changes, or the key is replaced, frozen, revoked or reset.
- **Delay:** a new address shows only after the block is final, about 20 minutes or more, and answers are cached for up to 5 minutes. A replaced address can still match during that time.
- **It does not show** that the owner controls the address or is honest, and it blocks no payment. Someone with both the owner wallet and the key can sign any address.
- **No withdrawal:** an address can be replaced, not removed.
- Released without an independent review.

First real record (2026-12-30, agent #28725, block 149634464): [`0xac425c33…30c6d`](https://robinhoodchain.blockscout.com/tx/0xac425c336ead23709273fb867a0580ff7159d6943f02cbabdb0e07079db30c6d).

The idea was inspired by the draft [ERC-8373](https://eips.ethereum.org/EIPS/eip-8373). This is QYRON's own format, not an implementation of that draft.

## Raeto's suggested limit

If Raeto has published a signed suggested limit for an agent, the passport shows it, but only when Raeto's signature is valid. The figure is Raeto's. QYRON does not set or enforce it.

Record format, rules and known limits: [reference/PASSPORT_ANCHOR_SPEC.md](reference/PASSPORT_ANCHOR_SPEC.md).
