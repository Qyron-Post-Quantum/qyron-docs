# QYRON Threat Model (Phases 1–2, refreshed for Phases 3–4)

> The Phase 1–2 table below is kept as written. The **Phase 3–4 refresh** section after it records how each threat is handled by the real contracts and web app.

Scope: the Quantum Vault MVP. That covers a non-custodial per-user vault on Robinhood Chain holding native ETH, where withdrawals need **both** an ECDSA signature (the owner's wallet) and an ML-DSA-44 signature verified on-chain.

Status legend:
- **Mitigated (P2):** implemented and tested in Phase 2.
- **Required (P3+):** a design obligation on a later phase.
- **Residual:** accepted and documented.

## Assets and trust boundaries
- **Assets:** ETH in vaults; the ML-DSA seed ξ; the ECDSA wallet key; the encrypted backup file and its password; the integrity of registered PQ keys.
- **Trusted:** the user's device at the time of signing, and the code-hash-pinned verifier bytecode as deployed.
- **Untrusted:** RPC providers, the frontend delivery path (until mitigated), backup files presented for restore, and all on-chain callers.

## Security assumptions
1. ML-DSA-44 is EUF-CMA secure (Module-LWE/SIS), including against quantum adversaries, at NIST category 2.
2. ECDSA/secp256k1 is secure against classical adversaries only. The hybrid stays secure while **either** scheme is unbroken, provided both keys are not compromised together.
3. The vendored verifier correctly implements FIPS 204 verification. It is unaudited; evidence is the upstream claims plus QYRON's independent tests (NIST ACVP on-chain, engine interop, mutation rejection, fuzzing).
4. `@noble/post-quantum` correctly implements FIPS 204. It is not independently audited; all 118 ACVP checks pass here.
5. Web Crypto `getRandomValues` is a CSPRNG.
6. Robinhood Chain executes EVM semantics as observed (verified on the live node via `eth_call`).

## Threats

| ID | Threat | Mitigation | Status |
|---|---|---|---|
| T-ECDSA | Classical (or quantum) compromise of the wallet key | Withdrawal also needs an ML-DSA signature; no classical-only path | Required (P3) |
| T-PQKEY | Theft of the ML-DSA seed | Seed never leaves the device; stored only encrypted; ECDSA still required | Mitigated (P2) for storage; Residual for device malware |
| T-BOTH | Device malware holding both keys | Out of scope for signature schemes; future Firewall (limits, timelocks) | Residual |
| T-FORGE | ML-DSA forgery | FIPS 204 verification on-chain; NIST vectors pass on the real bytecode | Mitigated (P2) |
| **T-PQ-DEGEN** | **Degenerate key** (t1 ≡ 0 or 1023 …): anyone can forge signatures, and PoP cannot detect it | Private key = KeyGen seed; every load re-runs KeyGen; centred-lift floor on every pk; blob builder refuses degenerate keys | Mitigated (P2) client-side; Required (P3): registration flow must use only engine-derived keys |
| **T-BLOB** | Registered blob ≠ `prepare(pk)`, or blob code swapped later | P2: deterministic TS blob builder, canonical output. P3: compare deployed code to the locally derived blob before registering; store `EXTCODEHASH` and re-check on every withdrawal | Required (P3) |
| T-HELPER | Malicious Keccak helper makes verify accept wrong messages | Verifier pins helper `EXTCODEHASH` in constructor and on every call (upstream) | Mitigated (vendored) |
| T-MALL | Signature malleability | ML-DSA: strict decoding, hint padding, strict norm (tested). ECDSA: P3 must enforce low-s and v ∈ {27,28}. Replay protection is the nonce, not signature uniqueness | Mitigated (PQ); Required (P3, ECDSA) |
| T-REPLAY | Replay of an authorization | Nonce bound in both halves; P3 vault must increment it before transfer | Mitigated (encoding); Required (P3) |
| T-XCHAIN | Cross-chain replay (e.g. a future Ethereum deployment) | chainId in the PQ message and EIP-712 domain; tested | Mitigated (P2) |
| T-XVAULT | Cross-vault replay | Vault address in the PQ message and EIP-712 `verifyingContract`; tested | Mitigated (P2) |
| T-RCPT / T-AMT | Recipient or amount manipulation | Both bound in both halves; mutation tests on-chain | Mitigated (P2) |
| T-NONCE | Nonce manipulation or skipping | Strict equality to the stored nonce | Required (P3) |
| T-EXPIRY | Deadline bypass | Deadline bound in both halves; P3 checks `block.timestamp <= deadline` (never `block.number`, which is L1-derived on Arbitrum) | Mitigated (encoding); Required (P3) |
| T-OP | Cross-operation confusion | Operation word + domain tag + version; a signature over the EIP-712 digest is rejected as a PQ authorization (tested) | Mitigated (P2) |
| T-ADMIN | Malicious admin, upgrade or bypass | Required design: no owner/admin role over user funds, no upgradeability, no emergency withdraw. The experimental deposit cap must not add a withdrawal bypass | Required (P3) |
| T-REENT | Reentrancy on ETH transfer | Checks-effects-interactions and nonce increment before the call; reentrancy guard | Required (P3) |
| T-DOS-GAS | Gas exhaustion / DoS | verify ≈ 1.31M gas, far below the 32M tx limit. The verifier is a view and fails closed. Blob size is checked exactly | Mitigated (P2); P3 must not loop over user-controlled arrays |
| T-DOS-KDF | Backup with huge Argon2 parameters freezes the client | Parameter ceilings (256 MiB, t ≤ 10, p = 1) enforced before the KDF; input size ≤ 4 KB | Mitigated (P2) |
| T-FRONTEND | Malicious or compromised frontend (signs a different intent, exfiltrates the seed) | P5/P7: self-hosted static build, CSP, SRI, no third-party scripts, show the decoded intent before signing, reproducible build hash published | Required (P5/P7) |
| T-SUPPLY | Dependency compromise | Exact pinned versions + lockfile; small dependency set (noble, viem); vendored verifier pinned to a commit with a sha256 of the helper hex | Mitigated (P2); Residual |
| T-RNG | Weak randomness | Only `crypto.getRandomValues`; throws if unavailable; no Math.random | Mitigated (P2) |
| T-LOSS | Loss of the PQ seed or backup → funds locked (no recovery bypass by design) | Encrypted backup + restore tested; P5 UX must force a backup before the first deposit | Partially mitigated; Residual |
| T-IMPL | Implementation flaws in the vendored verifier or noble | ACVP on-chain and off-chain, mutation and fuzz tests; independent audit required before public deposits | Residual (critical until audited) |
| T-SIDE | Timing side channels in JS signing (noble disclaims constant-time) | Signing happens on the user's own device; no remote signing oracle | Residual |
| T-BACKUP-CORRUPT | Corrupted or tampered backup | GCM + full-metadata AAD; fingerprint check after decrypt | Mitigated (P2) |
| T-REG | Wrong public key registered | Fingerprint shown to the user; registration verifies a fresh PQ signature from the engine-held seed; blob compared to the local derivation | Required (P3) |
| T-UNSOLICITED | Unsolicited ETH sent to a vault (selfdestruct or coinbase cannot be blocked) | Contract-level deposit cap on `deposit`/`receive`. Forced sends cannot be prevented at the protocol level; documented | Required (P3); Residual |
| T-SEQ | Sequencer censorship or screening (documented by Robinhood) | Out of QYRON's control; documented | Residual |

## Phase 3–4 refresh (against the implemented contracts and app)

| ID | Implementation | Evidence | Status |
|---|---|---|---|
| T-ECDSA | `withdraw` requires both signatures; no other function moves funds | `test_compromised_ecdsa_alone_cannot_withdraw`; E2E "attacker holds the ECDSA key and re-signs" → `InvalidPostQuantumSignature` | Mitigated |
| T-PQKEY | Seed in memory only; ECDSA still required | `test_pq_key_alone_cannot_withdraw`; E2E secret-leakage step | Mitigated; residual device malware |
| T-PQ-DEGEN | Registry centred-lift floor + PoP; app registers engine-derived keys only | `test_rejects_degenerate_keys_t1_zero_and_max`, `test_create_rejects_malformed_and_degenerate_keys` | Partially mitigated: seed binding not provable on-chain (ADR-3), **public-deposit blocker** |
| T-BLOB | Blob derived on-chain (ADR-1); code hash immutable in the vault and checked per withdrawal; app compares the deployed code to its local derivation | `test_prepare_matches_typescript_*`, `test_key_data_code_hash_mismatch_blocks_withdrawal`; E2E Security-tab check | Mitigated |
| T-MALL | Low-s, v ∈ {27,28}, exactly 65 bytes | `test_reject_malleable_or_malformed_ecdsa` | Mitigated |
| T-REPLAY / T-NONCE | Strict nonce equality; nonce incremented before the transfer | `test_reject_replay_and_nonce_skip`, invariant `nonce_counts_only_successful_withdrawals`; E2E replay → `BadNonce` | Mitigated |
| T-XCHAIN / T-XVAULT | `block.chainid` and `address(this)` in both messages | `test_reject_cross_chain_replay`, `test_reject_cross_vault_replay`, invariant `other_vaults_untouched` | Mitigated |
| T-RCPT / T-AMT | Bound in both halves | `test_reject_modified_recipient_amount_asset_deadline`, 2 fuzz tests; E2E tamper steps | Mitigated |
| T-EXPIRY | `block.timestamp <= deadline` | `test_reject_expired`; E2E expired | Mitigated |
| T-ADMIN | No owner, proxy, pause, rescue or rotation | `test_no_admin_rotation_or_recovery_entry_points` | Mitigated |
| T-REENT | `nonReentrant` + checks-effects-interactions | `test_reentrant_recipient_cannot_double_withdraw`, `test_deposit_token_reentrancy_blocked` | Mitigated |
| T-DOS-GAS | No loops over user data in the vault; withdraw about 1.42M gas | `GAS_REPORT.md` | Mitigated |
| T-REG | PoP bound to chain, factory, owner, fingerprint and index; app re-checks the result | `test_create_rejects_wrong_or_replayed_proof_of_possession` | Mitigated |
| T-UNSOLICITED | `receive` reverts; forced ETH and unsolicited tokens are withdrawable; the cap never blocks withdrawal | `test_forced_eth_is_owner_withdrawable_and_cap_never_blocks_withdrawal`, `test_unsolicited_tokens_are_owner_withdrawable` | Mitigated; forced sends residual |
| **T-TOKEN** (new) | Hostile ERC-20 behaviours (fee-on-transfer, rebasing, false return, reentrancy, lying balance); exact balance deltas + return checks | `test_deposit_token_modes`, `test_withdraw_token_hostile_modes_revert_without_state_change` | Mitigated for detectable behaviour; token choice is a trust decision |
| **T-FRONTRUN** (new) | A third party submits a signed withdrawal first; it can only execute the exact signed intent | `test_front_running_cannot_redirect_funds`; E2E relayed submission | Mitigated |
| **T-PUBLIC** (new) | Public deposits before audit; blocked by the immutable alpha allowlist, owner-only deposits and caps (ADR-5) | `test_create_rejects_non_alpha_creator`, `test_deposit_restrictions`; E2E `NotOwner`, `NotAlphaCreator` | Mitigated at contract level |
| T-FRONTEND | CSP, cross-checks, previews, no persistence (`FRONTEND_SECURITY.md`) | E2E headers, CSP-violation listener, secret-leakage checks | Mitigated; residual (full frontend + wallet-display compromise) |
| T-LOSS | Wizard forces backup + restore proof before creation; deposits gated on an unlocked (restored) key | E2E wizard and `deposit-blocked` | Mitigated (UX); residual by design |

## Unresolved risks (carried to later phases)
1. **No independent audit** of the verifier, the noble ML-DSA implementation, or QYRON code. This is a blocker for public deposits.
2. The upstream verifier's Keccak core bytecode is not reproducible from source (upstream disclosure). Its code hash is pinned.
3. **Key provenance** (T-PQ-DEGEN): seed binding cannot be proven on-chain. This is a blocker for public deposits pending review.
4. JS cannot guarantee secret erasure or constant-time execution.
5. Frontend integrity is implemented (CSP, cross-checks, no persistence). A published reproducible build hash and content-addressed hosting are Phase 7 items.
6. The L1 data-fee component on Robinhood Chain is unverified (`GAS_REPORT.md`).

Closed since Phase 2: the upstream 320-test suite now passes in an isolated container at the vendored commit (`research/upstream-suite/`).
