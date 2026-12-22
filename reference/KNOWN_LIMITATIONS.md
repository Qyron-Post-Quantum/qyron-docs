# Known Limitations

QYRON Quantum Vault is **Experimental Alpha**. It is unaudited, not deployed, and must not hold real funds.

## Security
1. **No independent audit.** This covers the QYRON contracts, the vendored Fireblocks `MLDSA44Verifier`, and `@noble/post-quantum`. Public deposits stay disabled in the contracts until an audit is complete and the operator explicitly approves.
2. **Key provenance cannot be proven on-chain.** The registry rejects malformed and degenerate keys and requires a proof of possession, but it cannot prove the key came from `KeyGen(seed)`. A user who registers a crafted key reduces only their own vault to ECDSA-only security.
3. **No recovery, by design.**
   - Losing the backup file, its password, or the wallet key locks the vault's funds permanently.
   - There is no admin, guardian, timelock or rotation.
4. **Device trust.**
   - The seed is in JavaScript memory while unlocked.
   - JavaScript cannot guarantee constant-time execution or erasure.
   - Malware on the signing device that holds both the unlocked seed and the wallet can withdraw.
5. **Frontend trust.** A fully replaced frontend can show false information. The mitigations are a strict CSP, the vault re-computing the digest, the wallet's own EIP-712 display, and a reproducible static build. See `FRONTEND_SECURITY.md`.
6. **Supported-token trust.** The one ERC-20 a factory supports is assumed honest (non-rebasing, non-reentrant). Hostile behaviours that are detectable revert, but the choice of token is a trust decision.
7. **Forced ETH.** ETH sent by `selfdestruct` or as a coinbase reward bypasses `receive()` and the cap. The owner can withdraw it.
8. **Chain-level risks are out of scope.** The vault does not change the security of Robinhood Chain, its sequencer (which can censor or screen), its bridge, or Ethereum.
9. **Upstream Keccak helper bytecode** is not reproducible from source. Its code hash is pinned.

## Functional
1. **Gas.**
   - A withdrawal costs 1,471,160 gas in the latest read-only mainnet estimate (local measurement 1,415,775).
   - Creating a vault with a new key costs 13,695,502 gas in the latest read-only mainnet estimate.
   - Nonzero L1 components were observed for creation and withdrawal. Exact signed-envelope fees and funding costs require fresh estimates (`GAS_REPORT.md`).
2. **One token per factory.** Each factory supports one ERC-20, plus ETH.
3. **One key per vault.** No key rotation; to change keys, create a new vault and move funds with a normal withdrawal.
4. **Browser-only signing.** The ML-DSA key is used only in the web app. There is no hardware-wallet support for ML-DSA yet.
5. **History** is read from vault events through the configured RPC. A pruned or rate-limited RPC can show incomplete history. Balances are always read live.
6. **Mainnet** has no deployment. The experimental-mainnet build shows "Not deployed".
7. **Ecosystem modules** (Scanner, Attack Lab, Firewall, Sentinel, Radar, Migration, Developer) have Phase 5 Coming Soon interfaces only. Controls are disabled; no future utility is operational.

## Phase 6 clarification (2026-12-08)
- The centred-lift floor is a custom enrollment restriction, not a FIPS 204 public-key validity rule or proof of honest key generation. It rejects canonically encoded low-spread inputs; no exhaustive proof that every possible honest KeyGen output passes is available. The existing engine key and five NIST fixture keys pass, and exact coefficient/count boundaries are regression-tested. No cryptographic parameter or verifier source was modified.
- The floor accepts synthetic keys containing exactly 512 large coefficients. Acceptance of preparation alone does not establish forgery resistance or successful proof of possession. Residual crafted-key provenance remains a public deposit blocker.
- First restricted mainnet alpha is ETH only: the deployment script rejects nonzero token or token cap on chain 4663. Unsolicited unsupported ERC-20 transfers cannot be prevented and cannot be withdrawn through this ETH-only configuration.
- Nonce exhaustion uses Solidity checked addition: a theoretical successfully authorized withdrawal at nonce `2^256-1` would revert rather than wrap. Reaching that state naturally is infeasible; this is source-level reasoning, not a completed full-signature exhaustion test.
- No line/branch coverage percentage, formal verification, mutation score or independent audit is claimed by the Phase 6 fuzz campaigns. Multiple seeds and substantial execution improve evidence but do not prove absence of vulnerabilities.

## Phase 7 preparation (2026-12-09)
- The deployment record's code hashes are served from the same origin as the frontend. They bind the build to one contract graph but cannot detect a compromised host that replaces both (QF-24).
- The raw Keccak helper cannot be source-verified on Blockscout. Its identity rests on the pinned code hash.
- Gas and fee figures are read-only estimates at one block and one price. The L1 component varies with the L1 base fee; the 25% gas-limit headroom covers it at current levels, which are about 1% of gas.
- Bridge and on-ramp fees for funding the deployer are not priced.
