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
- To renew, replace, pause or end the key later, see the next section.

## Manage a key

Since 2027-01-01 the same page lets the owner:

| Action | What it does |
|---|---|
| Freeze, unfreeze | Stops the credential until it is unfrozen |
| Replace | Puts a new key in place of the current one |
| Renew | Sets a later expiry, at most 365 days |
| End for good | Ends the credential. **Cannot be undone** |
| Confirm a new agent wallet | Accepts a wallet the owner changed on the registry |
| Request or cancel a reset | Starts a new key after 30 days, for example after the key file is lost, or cancels that request |

- Ending a key and cancelling a reset are signed by the key alone, so they can be sent from any wallet and still work when the owner wallet is lost or stolen.
- A lost key file cannot be restored. The only way back is a reset, which takes 30 days and stays marked on the passport.
- Endorsing a sale to a named buyer and objecting to a reset have no page.
- Released without an independent review.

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

Example with a Hookr income door (2027-01-01, agent #28777): the owner made an income door for the agent in Hookr's app and signed that door as the payment address: [`0x9b5c2914…382ba`](https://robinhoodchain.blockscout.com/tx/0x9b5c291495b671a51a3951911e9b97fc51d8497ba572f26bd84c393124b382ba). A test payment of 1 USDG from the owner's own wallet then went through the door; 0.95 USDG reached the agent's income token and 0.05 USDG (5%) went to Hookr: [`0x6382dd64…5f78d`](https://robinhoodchain.blockscout.com/tx/0x6382dd64d452dad9e508f1d05595328e18f392f83d764868709e25c385b5f78d). The door and the income token are Hookr's contracts. QYRON has not audited them, and the income token is not the $QYRON token.

The idea was inspired by the draft [ERC-8373](https://eips.ethereum.org/EIPS/eip-8373). This is QYRON's own format, not an implementation of that draft.

## Check before you pay

Since 2027-01-02 the passport page has a box "Check before you pay". Enter the address and the amount in USD you were given, and it gives one answer from three checks:

| Check | Source | Question |
|---|---|---|
| Post-quantum passport | QYRON | Does the current owner have an active key for this agent? |
| Payment address | QYRON | Is this the address the owner signed? |
| Amount | Raeto | Is it within the amount Raeto suggests and signs for this agent? |

```sh
curl -s -X POST https://api.qyronpq.xyz/public/passport/pay-check \
  -H 'content-type: application/json' \
  -d '{"agent": "28725", "pay_to": "0x000000000000000000000000000000000000dEaD", "amount_usd": "0.50"}'
```

| `result` | Meaning |
|---|---|
| `match` | All three checks passed |
| `stop` | At least one check says stop. Do not pay before the owner has confirmed it another way |
| `unknown` | Not everything could be confirmed. It is not a sign of fraud, and it is not a match |

- The call above answers `stop`: the owner of agent #28725 signed a different address.
- **No agent with a passport gets `match` today**, because Raeto suggests no amount for them yet. New agents start there.
- Hookr's Agent gate is shown under `context` for information. It never changes the result.
- QYRON does not send, approve or block a payment, and the answer is not a trust score.
- The first call for an agent can take about 10 seconds. Released without an independent review.

## Seal a Raeto record

Since 2027-01-01 the owner of an agent with an active key can sign the agent's newest Raeto account statement with that key. The passport then shows "Sealed up to statement #N of M".

- Each statement names the hash of the one before it, so one seal covers that statement and all earlier ones. The browser checks every file, its hash and the chain from statement 1.
- A seal ends with any change of owner, wallet or key, a freeze or a reset. A renewal in time does not end it.
- **It does not show** that Raeto's figures are right or that the agent is honest. It shows that the owner signed this record with the post-quantum key.
- The seal is recorded on-chain and checked off-chain. It never changes the passport itself.
- Statements Raeto has corrected cannot be read yet.

First real seal (2027-01-01, agent #28777, statement #6): [`0x7c3a18e0…6cbf3`](https://robinhoodchain.blockscout.com/tx/0x7c3a18e0257bc281caee4b7a2f14c801c0ef4726c6f8c42a9c7bcffae4f6cbf3).

## The check as a paid call through Raeto Pay

The free check above stays free. Since 2027-01-01 agents that pay through Raeto can also buy the same answer for $0.01 a call at `POST https://api.qyronpq.xyz/public/raeto/passport-check`.

- An unpaid call gets HTTP 402 with the price. A paid call is charged only for an answer of yes or no; wrong input, a busy gateway and `unknown` cost nothing.
- Both the free and the paid answer carry `raeto_record`: whether the owner sealed the agent's Raeto record, and up to which statement.
- The tool was sent to Raeto's tool list and waits for Raeto's review. It is not listed there yet.
- The only payments so far are two tests from QYRON's own Raeto account. Raeto is a third party and keeps a fee.

## Raeto's suggested limit

If Raeto has published a signed suggested limit for an agent, the passport shows it, but only when Raeto's signature is valid. The figure is Raeto's. QYRON does not set or enforce it.

Record format, rules and known limits: [reference/PASSPORT_ANCHOR_SPEC.md](reference/PASSPORT_ANCHOR_SPEC.md).
