# Security disclosures

> **QYRON is experimental and unaudited.** No component has had an independent audit or review: not the QYRON contracts, not the vendored ML-DSA-44 verifier, and not `@noble/post-quantum`. Use only amounts you can afford to lose.

## What the design maintains

- Owner withdrawals and allowance changes require **both** an ECDSA (EIP-712) signature and an ML-DSA-44 signature verified on-chain. No admin, developer, backend or recovery path bypasses either.
- Owner private keys and the ML-DSA-44 seed are generated and used on the owner's device. They are never sent to QYRON. Backups are encrypted (Argon2id + AES-256-GCM) and never uploaded by QYRON.
- Agents can spend only within a dual-signed allowance, and owners or guardians can freeze or revoke at any time.

## What it does not protect against

- **Unaudited code.** A verifier bug could accept a forged ML-DSA-44 signature (the ECDSA signature would still be required) or reject valid ones and block withdrawals.
- **Key loss.** Losing the ML-DSA-44 seed and its backup, or the owner wallet key, permanently locks owner withdrawals.
- **Key provenance.** The chain cannot prove that a public key came from honest key generation. A crafted key weakens only its own Treasury.
- **Caps are not loss caps.** The 0.001 ETH cap limits normal deposits only. ETH can be force-sent above it.
- **Compromised wallet or device.** A compromised device or a wallet that shows misleading prompts defeats page-level controls. Always check the wallet's EIP-712 prompt.
- **Not "quantum-proof".** ML-DSA-44 is a NIST-standardized post-quantum scheme (FIPS 204, category 2). The owner wallet's ECDSA key, the chain itself and the agent's ECDSA key remain classical.
- **JavaScript limits.** Client-side code cannot guarantee constant-time execution or erasure of secrets.

## Agent features

- **Swap proposals use real funds.** An agent can propose a QYRON swap on Hookr, but only the owner's wallet can sign it. QYRON's limits (0.0002 ETH per swap, 3 approved swaps per 24 hours, 5% price impact) are checked by the gateway and the website, not by a contract. The Hookr pool contracts are third-party.
- **Priors and x402 use real funds.** Borrowing, repaying and paying need the owner's signature each time. Priors is a third party with no independent audit known to us.
- **A connected AI client is outside QYRON's control.** It receives no wallet key, but it can read the agent's data and place simulated trades.
- **Agent Passport credentials enforce nothing.** They are recorded on-chain and verified off-chain. The registration and key management pages, signed payment addresses, the address check, "Check before you pay" and the Raeto record seal were released without an independent review. A bug in a check could report a match for a wrong address or show a seal that should not count. Ending a key and losing the key file cannot be undone. "Check before you pay" also relies on Raeto's signed figures, and QYRON does not check that they are right. See [AGENT_PASSPORT.md](AGENT_PASSPORT.md).
- **Sealed inference depends on third parties.** It relies on Intel, NVIDIA and OffRouter's enclave software. Receipts and attestation use classical signatures. It was released without an independent review, and a bug could show a check as passed when it should not. See [SEALED_INFERENCE.md](SEALED_INFERENCE.md).

## Wallet compatibility and Option B

Treasury+ transactions use one of two routes. The application chooses based on what the wallet supports.

**Option A, strict (preferred).**
- The wallet returns the exact signed transaction.
- The application checks it against the reviewed transaction before broadcasting once.
- The sender must be a standard account, with no account code.

**Option B, wallet-sent (fallback, explicit consent per transaction).**
- Used when the wallet cannot return raw signed transactions, or when the account is already delegated to the pinned MetaMask EIP-7702 smart-account code. The wallet builds, signs and sends the transaction (`eth_sendTransaction`).
- QYRON can verify it **only after it is mined**. The wallet could rewrite the transaction before broadcast.
- An EIP-7702 delegation applies to the **whole account**. Signatures you give to any other site can act through it, and the 0.001 ETH Treasury cap does not limit that exposure. It extends to every asset the account holds.
- There is no automatic retry or reversal. An unresolved transaction locks Treasury+ actions for that wallet until the owner signs a Recover. Recover is refused while an EIP-7702 delegation is active: switch the account back to a regular account first (in MetaMask, "Switch back to regular account").

**Refused:** unknown EIP-7702 delegations, and wallets that alter a signed probe transaction.

## Reporting a vulnerability

Please report privately through GitHub's **private vulnerability reporting** on the affected repository. Do not open a public issue, and never include real private keys or seeds.
