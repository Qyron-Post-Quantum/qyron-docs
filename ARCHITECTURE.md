# Architecture

QYRON separates **who owns capital** from **who may spend it**. The owner's keys stay on the owner's device. The agent receives a narrow, revocable allowance that the contract enforces.

```
 Owner device                         Robinhood Chain (4663)
 ┌──────────────────────┐             ┌──────────────────────────────────────┐
 │ EVM wallet (ECDSA)   │──EIP-712───▶│ QuantumTreasuryPlus                  │
 │ ML-DSA-44 seed (PQ)  │──FIPS 204──▶│  ├─ verifies ECDSA (low-s)           │
 └──────────────────────┘             │  ├─ verifies ML-DSA-44 ──▶ MLDSA44Verifier
                                      │  ├─ checks key data ────▶ QyronKeyRegistry
 Agent                                │  └─ enforces allowance caps          │
 ┌──────────────────────┐   agentSpend│                                      │
 │ agent EOA (ECDSA)    │────────────▶│ QuantumTreasuryPlusFactory (creates) │
 └──────────────────────┘             └──────────────────────────────────────┘
```

## Components

| Component | Role |
|---|---|
| `QuantumTreasuryPlusFactory` | Creates Treasuries with pinned verifier and registry, ETH only, an immutable 0.001 ETH normal-deposit cap |
| `QuantumTreasuryPlus` | Holds ETH. Enforces dual-signed owner operations, owner-only deposits, freeze and revoke, and capped agent spending |
| `MLDSA44Verifier` | Vendored Fireblocks EVM verifier for ML-DSA-44 (unaudited upstream) |
| `QyronKeyRegistry` | Derives verifier key data from the public key on-chain and binds it by `EXTCODEHASH`; re-checked on every use |
| `@qyron/crypto` | Client-side key generation, signing, authorization encoding and encrypted backup |

## Authorization binding

Every dual-signed operation binds **chain ID, contract address, operation, all parameters, a nonce and a deadline**:
- in an EIP-712 struct for the ECDSA half;
- in a domain-separated message for the ML-DSA-44 half.

Both halves must verify, and nonces cannot be replayed. See [reference/WITHDRAWAL_AUTHORIZATION_SPEC.md](reference/WITHDRAWAL_AUTHORIZATION_SPEC.md) for the V1 encoding; Treasury+ uses the same construction, implemented in `QyronTreasuryAuth.sol` and `qyron-crypto/src/treasuryAuth.ts`.

## What is not in the contract

There is no admin key, upgrade, proxy, `delegatecall`, `selfdestruct`, arbitrary call, token approval or recovery path. Losing the ML-DSA-44 seed (and its encrypted backup) or the owner wallet key permanently locks owner withdrawals, by design.

## Off-chain services

The web application and the QYRON gateway (Guard, Sentinel, Radar, MCP agent interface, paper trading) are operated by QYRON and are not open source. They cannot move Treasury funds on their own: every fund-moving action is a transaction signed by the owner or by an agent within its allowance.
