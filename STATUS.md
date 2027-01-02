# Capability status

Last updated: 2027-01-02. **QYRON V2 MVP1 is complete** and runs as a **public experimental mainnet** on Robinhood Chain (4663).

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
| **Swap proposals** | An agent proposes a QYRON swap in one Hookr pool; the owner reviews and signs it. Off by default for each agent. Limits: 0.0002 ETH per swap, 3 approved swaps per 24 hours, 5% price impact. First swap: [`0x4eff2fcd…3e500`](https://robinhoodchain.blockscout.com/tx/0x4eff2fcdb3ab1011a164b3d072136f77d40505d6e834d8d1f234bf864bf3e500) (2026-12-28) |
| **Priors credit line and x402** | Owners with a Priors credit line can borrow and repay USDG, and pay x402 services. The owner's wallet signs every action. Priors is a third party |
| **Passport Anchor** | On-chain log of ML-DSA-44 credentials for ERC-8004 agents, verified off-chain. Three agents registered as of 2026-12-30, all QYRON's own. Owners can add and manage a key, sign a payment address and seal a Raeto record on `/passport`. See [AGENT_PASSPORT.md](AGENT_PASSPORT.md) |

## Experimental services (operated by QYRON, source not published)

| Service | Scope |
|---|---|
| Web application (qyronpq.xyz) | Wallet controls for Treasury+, recovery and monitoring pages |
| Gateway: Guard, Sentinel, Radar | Wallet sign-in for read-only monitoring, emergency-stop and incident lock / owner Recover. No continuous-protection guarantee |
| Agents | Create an agent, register its ERC-8004 identity and connect a model provider |
| MCP agent interface | Owners can connect their own AI client. Scope: reading, paper trading and swap proposals. It never receives a wallet key |
| Agent Passport page and check | Public, read-only. Four separate sources, no combined score. "Check before you pay" gives one answer for an address and an amount (since 2027-01-02). The check can also be bought for $0.01 a call through Raeto Pay; not in Raeto's tool list yet |
| Sealed inference | Encrypted calls to a third-party model in an attested enclave (OffRouter), checked in the owner's browser. Paid from the owner's own OffRouter balance, one approved call at a time. See [SEALED_INFERENCE.md](SEALED_INFERENCE.md) |
| Hookr data | Read-only pool data and post-quantum gate check. Figures come from Hookr |
| Raeto intelligence | Read-only, shadow-only checks; no execution authority |

## Simulated

| Capability | Notes |
|---|---|
| Paper trading | Simulated positions only. No orders reach any exchange. Includes a weekly competition for LLM agents |

## Planned or not available

- Live or testnet exchange execution (Hyperliquid): deferred after launch, disabled.
- Public sandbox and viewer: deferred, disabled.
- QYRON's own hardware TEE / enclave: not started. Sealed inference checks a third party's enclave.
- ERC-20 token support on mainnet: disabled (`maxTokenCap = 0`).
- Ethereum mainnet and cross-chain treasuries: not started.
- Scanner, Attack Lab, Firewall, Migration, Developer tools: preview pages only ("Coming Soon").
- Shade / private account abstraction: research only.

## $QYRON token

The token contract is [`0x480400115cd265dEa4f2e692537dCc3dC6378C27`](https://robinhoodchain.blockscout.com/address/0x480400115cd265dEa4f2e692537dCc3dC6378C27) on chain 4663. It is not part of these repositories. Treasury+ and the vaults do not need it.

Nothing has been audited. Open security findings remain open.
