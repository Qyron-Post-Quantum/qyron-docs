# Public Quantum Vault Architecture (Phase 9)

**Status (updated 2026-12-15): DEPLOYED** on chain 4663 at `0x9BB63728f90c486F52a82E83fb19A0390F896D53` on 2026-12-09, under the operator waiver in `PHASE_9_OPERATOR_WAIVER.md`. The waiver is risk acceptance, **not** an independent review. The manifest is ACTIVE. QF-01, QF-16 and QF-29 remain open. The pre-deployment text below is kept as the historical design record.

## 1. Decision summary

| Question | Decision | Why |
|---|---|---|
| Change the deployed alpha contracts? | **No.** The alpha factory, its allowlist and its vaults stay as they are. | Immutable by design; there is no setter or bypass, and none is added. |
| New public factory? | **Yes:** `contracts/src/QuantumVaultPublicFactory.sol` (~80 lines). | The only change needed is removing the allowlist. |
| New vault contract? | **No.** It reuses the unchanged `QuantumVault`. | It already has owner-only deposits, a per-vault cap, dual-signature withdrawal, nonReentrant, low-s ECDSA, blob code-hash binding, no admin, and token disabled when `token = 0`. It is covered by 37 + 14 Forge tests and the invariant suite. |
| Reuse `MLDSA44Verifier` `0x24D4…3FD7`? | **Yes.** | It is stateless, pure and STATICCALL-safe, has an exact-match verified source, and its runtime hash is pinned. Its verdict depends only on (blob code, message, signature). |
| Reuse `QyronKeyRegistry` `0x6985…D557`? | **Yes. No separate public registry is needed.** | `register()` is already permissionless and keyed by `keccak256(pk)`. A blob is a pure function of `pk`, deployed by CREATE2 from the registry, and has no owner. A shared blob between alpha and public vaults is harmless (tested: `test_permissionless_creation_shares_blob_with_alpha`). Withdrawals never call the registry, and each vault pins its blob's code hash. |
| Reuse the Keccak helper `0x5d13…c8Ad`? | **Yes**, implicitly through the verifier and registry. | Its code hash is pinned in both, and the public factory's constructor re-checks `registry.HELPER().codehash`. |
| ERC-20 support? | **No** (`token = 0`, `tokenCap = 0` are hard-coded). | Token support needs its own review (ADR-6 honest-token assumption). |
| Third-party deposits? | **No**, owner-only (unchanged vault). | This prevents cap griefing and unsolicited-balance confusion. Third parties can still force ETH in (§4). |

Deploying only the factory costs **1,850,976 gas**, measured on a mainnet fork. That is about **0.000037 ETH ≈ IDR 982 at 0.020 gwei** (estimate), compared with about 8.05M gas to redeploy the verifier and registry.

## 2. Contract

`QuantumVaultPublicFactory(IMLDSAVerifier verifier, QyronKeyRegistry registry, uint256 ethCap)`

- **Constructor checks:** `ethCap > 0`; the verifier and registry have code; `registry.HELPER().codehash` equals the pinned F1600 hash.
  - The verifier's identity cannot be proven inside the EVM, because its helper immutable is private. On chain 4663, `script/DeployPublic.s.sol` therefore requires the exact addresses **and** runtime code hashes from `deployments/4663.json`. Both addresses are public immutables that the frontend manifest check re-verifies. (QF-28)
- **`createVault(pk, popSig)`** is permissionless and proceeds in this order:
  1. `registry.register(pk)` deploys or returns the blob. This step rejects wrong-length and degenerate keys.
  2. Verify the ML-DSA-44 proof of possession over `registrationMessage(chainId, thisFactory, msg.sender, keccak256(pk), index)`. A verifier revert counts as rejection.
  3. Deploy `new QuantumVault(msg.sender, verifier, blob, fp, ethCap, address(0), 0)`.
  4. Record the vault and emit `VaultCreated`.
- **Discovery:** `vaultsOf(owner)`, `vaultCount(owner)`, `isVault(addr)`, and the `VaultCreated` event (indexed owner, vault and fingerprint).
- **History:** the vault events `Deposited(asset, from, amount)` and `Withdrawn(asset, recipient, amount, nonce)`, plus `nonce()`.
- **No** owner, setter, pause, upgrade, fee, sweep, recovery, delegatecall or selfdestruct.

### Domain separation and replay

| Signed object | Bound to | Tested by |
|---|---|---|
| PoP (ML-DSA, 256 bytes, op 2) | chain, **factory**, owner, pk fingerprint, owner's vault index | alpha PoP rejected by the public factory; a front-runner copying pk + PoP is rejected; an index replay is rejected |
| Withdrawal PQ (ML-DSA, 320 bytes, op 1) | domain tag, version, op, chain, **vault**, asset, recipient, amount, nonce, deadline | cross-chain, cross-vault (same owner and same key across alpha V0 and public P1), wrong key, amount and recipient tamper |
| Withdrawal ECDSA (EIP-712) | domain `QYRON Quantum Vault`/`1`/chain/**vault**; same fields | missing, unauthorized signer, high-s, cross-chain (`vm.chainId`), cross-vault |
| Nonce | per vault, sequential, consumed only on success | replay, skipped nonce, revert keeps the nonce |

The PoP (256 bytes) and the withdrawal message (320 bytes) differ in operation code and length, so neither can stand in for the other.

## 3. Key lifecycle (user-owned)

- **Generation:** in the browser, from a 32-byte KeyGen seed (`@noble/post-quantum`, FIPS 204). The seed is the private key and never leaves the device.
- **Enrollment:** a PoP signature from the same seed, with on-chain blob derivation. The centred-lift floor rejects degenerate keys. This is an enrollment policy, **not** a proof of honest KeyGen (QF-01/QF-19, still a public blocker).
- **Backup:** Argon2id + AES-256-GCM file (`KEY_BACKUP_FORMAT.md`). It is never uploaded and never written to localStorage.
- **Restoration:** the user decrypts the file and checks that the re-derived public key fingerprint equals `vault.pkFingerprint()`.

### Lost or corrupted PQ key: explicit handling

There is **no recovery path, by design.** No rotation, guardian or admin exists, and adding one would create the signature bypass this project forbids. If the seed and every backup are lost, or every backup is corrupted, that vault's funds are **permanently locked** (`test_total_loss_of_pq_key_locks_funds`). Mitigations:

1. Before the first deposit, the frontend **must** require a successful restore of the downloaded backup, with the fingerprint matching the vault (see `PUBLIC_FRONTEND_INTEGRATION.md`).
2. The per-vault cap bounds the amount at risk.
3. The UI must state the consequence plainly before creation.

A lost **ECDSA** key also locks funds, because both signatures are always required. Compromise of one key alone cannot withdraw anything (tested).

## 4. Deposit cap: exact semantics

The vault checks `address(this).balance > ethCap` **after** receiving `msg.value`, inside `depositETH` only.

| Property | Answer |
|---|---|
| What it limits | The vault's **ETH balance at deposit time**. It does not limit cumulative deposits, per-user exposure or withdrawals. |
| Proposed initial public value | **0.001 ETH per vault.** `DeployPublic.s.sol` refuses more than this on chain 4663. |
| Re-deposit after withdrawal | Allowed, up to the cap again. |
| Bypass 1: many vaults | One owner may create unlimited vaults, each paying about 13.54M gas (~0.00027 ETH at 0.020 gwei). Per-user exposure is therefore **unbounded**. |
| Bypass 2: forced ETH | Third parties can force ETH in (SELFDESTRUCT or coinbase), pushing the balance above the cap. This is the forcer's own money and is withdrawable by the owner. It only blocks further owner deposits until the balance drops (tested). |
| Withdrawals | Never gated by the cap (tested). |

The cap is a **loss-limiter for an unaudited system, not a security control.** It does not substitute for the independent review.

## 5. DoS and gas

- `createVault` costs about 13.54M gas (fork-measured). The per-transaction gas limit on chain 4663 is 32,000,000 (`arbGasInfo`). The caller pays for all registry storage and computation.
- No loop is bounded by user-controlled global state. `vaultsOf(owner)` grows only with that owner's own paid creations.
- A key registered first by someone else returns the identical deterministic blob, so there is no squatting. Only the registry can CREATE2 at the blob address.
- `withdraw` costs about 1.42M gas, and its cost is independent of history.
- Verifier gas is bounded by fixed-size inputs. Malformed lengths are rejected early.

## 6. Threat model delta (public vs alpha)

| Threat | Alpha | Public | Control |
|---|---|---|---|
| An arbitrary address creates a vault | Blocked by allowlist | Allowed, intended | PoP binds owner + factory; vaults are isolated |
| A crafted or degenerate key | Developer only | Any user, or a malicious frontend | Centred-lift floor. The residual (QF-01) remains a **public blocker**, and ECDSA is still required |
| Third-party deposits or griefing | Owner-only | Owner-only | Unchanged vault |
| Mass vault creation (state growth) | n/a | Caller-paid, about 13.5M gas each | Economic only |
| Loss of the user's PQ key | Developer | End users | Mandatory backup-restore gate, cap, disclosure |
| A malicious or replaced frontend | QF-11/QF-24 | Larger audience | CSP, runtime-hash manifest, wallet shows EIP-712 fields. The residual remains |
| Wallet dependency DoS (Zod) | QF-29 | Same | Open; see the Phase 10 report |

## 7. Deployment procedure (when, and only when, approved)

1. Complete the independent review covering the factory, vault, registry, verifier, signing and backup. Resolve or explicitly accept QF-01, QF-16 and QF-29 in writing.
2. Confirm the deployer's custody (QF-25), then run a fresh fork dry run:
   `forge script script/DeployPublic.s.sol --fork-url <fork>` with `QYRON_VERIFIER`, `QYRON_REGISTRY` and `QYRON_PUBLIC_ETH_CAP_WEI=1000000000000000`. The script pins both dependencies' addresses and code hashes.
3. Obtain explicit operator approval for that one transaction. Both `QYRON_OPERATOR_AUTHORIZED=true` and `QYRON_PUBLIC_RELEASE_APPROVED=true` must be set. Broadcast from the operator's wallet; the agent never signs.
4. Verify the receipt, runtime (immutables: verifier, registry, cap), and Blockscout exact-match source. Write `deployments/4663.public.json` and add the factory hash to the frontend manifest.
5. Run a mainnet E2E with a developer-owned vault, in the same shape as Phase 8, before announcing.

## 8. Evidence

- Forge: `contracts/test/PublicFactory.t.sol` (14 tests, 2 fuzz at 10,000 runs) and `PublicDeploymentSafetyTest` (4). The full suite is 92/92: `research/phase9/forge-full.log`, `fuzz-10k.log`.
- Mainnet fork: `research/phase8/rehearsal-pass1.json`, `checks.publicFactoryOnRealDeployments`. A non-allowlisted address created, funded and withdrew from a public vault wired to the **deployed** verifier and registry.
- Slither: `research/phase9/slither.json`. Same scope as the Phase 6 baseline: 4 High / 9 Low / 11 informational / 0 Medium. The only delta is the two public-factory reentrancy Lows (QF-26).
