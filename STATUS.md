# Capability status

Last updated: 2026-12-23. **QYRON V2 MVP1 is complete** and runs as a **public experimental mainnet** on Robinhood Chain (4663).

Labels used here:
- **Live:** running on mainnet with real funds. Still experimental and unaudited.
- **Experimental service:** operated by QYRON; scope limited as stated.
- **Simulated:** no real funds or orders.
- **Planned:** not available.

## Live

| Capability | Notes |
|---|---|
| **Treasury+ (ETH only)** | Create a Treasury through the public factory, deposit, set a bounded agent allowance, agent spend, freeze, revoke, withdraw. An immutable **0.001 ETH normal-deposit balance cap** applies per Treasury. Tokens are disabled on 4663 |
| **Dual authorization** | Owner withdrawals and allowance changes require **ECDSA (EIP-712) + ML-DSA-44 (FIPS 204)**. ML-DSA-44 is verified on-chain by EVM bytecode |
| **Bounded agent permissions** | Agents spend with their own ECDSA key inside the allowance: per-transaction cap, period cap, lifetime cap, expiry and 1–8 allow-listed recipients |
| **Mainnet lifecycle** | Completed and recorded on mainnet: create, link, deposit, allowance, actual agent spend, freeze, revoke and dual-signature withdrawal. Transactions are listed in the public changelog: https://qyronpq.xyz/changelog.xml |
| **V1 Quantum Vault** | Dual-signature vault. The restricted factory is deployed, and so is a public factory with an immutable 0.001 ETH cap per vault |

## Experimental services (operated by QYRON, source not published)

| Service | Scope |
|---|---|
| Web application (qyronpq.xyz) | Wallet controls for Treasury+, recovery and monitoring pages |
| Gateway: Guard, Sentinel, Radar | Wallet sign-in for read-only monitoring, emergency-stop and incident lock / owner Recover. No continuous-protection guarantee |
| MCP agent interface | Agent access within approved read and paper scope |
| Raeto intelligence | Read-only, shadow-only checks; no execution authority |

## Simulated

| Capability | Notes |
|---|---|
| Paper trading | Simulated positions only. No orders reach any exchange |

## Planned or not available

- Live or testnet exchange execution (Hyperliquid): deferred after launch, disabled.
- Public sandbox and viewer: deferred, disabled.
- Hardware TEE / enclave attestation: not started.
- ERC-20 token support on mainnet: disabled (`maxTokenCap = 0`).
- Ethereum mainnet and cross-chain treasuries: not started.
- Scanner, Attack Lab, Firewall, Migration, Developer tools: preview pages only ("Coming Soon").
- Shade / private account abstraction: research only.
- $QYRON token: not launched; no token contract exists.

Nothing has been audited. Open security findings remain open.
