# Treasury+

Treasury+ is an ETH treasury that an owner controls with two signatures and that an AI agent can spend from only within an allowance.

> Live on Robinhood Chain mainnet. **Experimental, unaudited.** ETH only. Immutable **0.001 ETH normal-deposit balance cap** per Treasury.

## Roles

| Role | Can do | How |
|---|---|---|
| **Owner** | withdraw; create or modify an allowance; set a guardian; unfreeze | ECDSA (EIP-712) **and** ML-DSA-44, both over the same operation, nonce and deadline |
| **Owner** | deposit ETH; revoke an allowance; freeze | an ordinary transaction from the owner address |
| **Guardian** | freeze | an ordinary transaction from the guardian address |
| **Agent** | `agentSpend(allowanceId, recipient, amount)` | an ordinary transaction from the agent address, inside the allowance |

Revoke and freeze can only reduce authority, so they need a single signature. Anything that grants or restores authority, or moves funds to the owner's chosen recipient, needs both signatures.

## Allowances

An allowance (`setAllowance`) fixes:

| Field | Meaning |
|---|---|
| `agent` | the only address that may spend |
| `asset` | ETH (tokens are disabled on 4663) |
| `maxPerTx` | maximum per spend |
| `periodCap`, `periodSeconds` | rolling budget per period |
| `totalCap` | lifetime budget; never reset by period rollover or modification |
| `expiry` | spends are valid while `block.timestamp <= expiry` |
| `recipients` | 1–8 allow-listed recipients, sorted and unique |

A spend reverts with a specific error (`PerTxCapExceeded`, `PeriodCapExceeded`, `TotalCapExceeded`, `AllowanceExpired`, `AllowanceRevokedError`, `BadRecipient`, `TreasuryFrozen`, …) when any bound is exceeded. Agents do not need a fresh PQ signature for each spend. The PQ-protected decision is the allowance itself.

## Lifecycle

1. **Create** a Treasury through `QuantumTreasuryPlusFactory.createTreasury(pk, popSig)`. The owner registers an ML-DSA-44 public key and proves possession of it with an ML-DSA-44 signature, which is verified on-chain.
2. **Deposit** ETH from the owner address (`depositETH`). Plain ETH transfers revert.
3. **Authorize** an agent with a dual-signed `setAllowance`.
4. The **agent spends** within bounds.
5. **Freeze** (owner or guardian) or **revoke** (owner) at any time to stop spending.
6. **Withdraw** with a dual-signed `withdraw`.

This full lifecycle has been completed on mainnet; see https://qyronpq.xyz/changelog.xml for the transactions.

## Limits to understand

- The 0.001 ETH cap limits **normal deposits**, not losses. ETH can be force-sent above it (this grants no withdrawal rights).
- The cap does not limit what a compromised or rewriting wallet can move from the **owner's own account**. See [SECURITY_DISCLOSURES.md](SECURITY_DISCLOSURES.md).
- A Treasury cannot be upgraded. Lost owner keys cannot be recovered.

Contract source and ABIs: [`qyron-contracts`](https://github.com/Qyron-Post-Quantum/qyron-contracts) (`src/v2/`).
