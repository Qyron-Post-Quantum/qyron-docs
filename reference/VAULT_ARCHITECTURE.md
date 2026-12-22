# Quantum Vault Architecture (Phase 3)

Status: implemented and tested on a local EVM. **Not deployed. Unaudited.**

Sources:
- `contracts/src/QuantumVaultFactory.sol`
- `contracts/src/QuantumVault.sol`
- `contracts/src/QyronKeyRegistry.sol`
- `contracts/src/QyronWithdrawalAuth.sol`
- vendored `contracts/src/vendor/fireblocks-mldsa/` (Fireblocks `MLDSA44Verifier` @ cca262b, MIT, unaudited, not modified)

## Contracts

```
QuantumVaultFactory (no owner, no setters)
 ├─ constructor deploys → MLDSA44Verifier(helper)   (cannot be substituted)
 ├─ constructor deploys → QyronKeyRegistry(helper)   (cannot be substituted)
 ├─ immutable: ethCap, token, tokenCap; storage: isAlphaCreator (set once in constructor)
 └─ createVault(pk, popSig)
      ├─ require isAlphaCreator[msg.sender]                     (contract-level alpha restriction)
      ├─ registry.register(pk) → blob                           (blob derived ON-CHAIN from pk)
      ├─ verify ML-DSA PoP over registrationMessage(chain, factory, owner, keccak(pk), index)
      └─ new QuantumVault(owner, verifier, blob, keccak(pk), caps, token)

QuantumVault (every configuration value immutable; state = nonce + reentrancy lock)
 ├─ depositETH()            owner only, cap enforced
 ├─ depositToken(amount)    owner only, exact balance delta required, cap enforced
 ├─ receive()               reverts (plain transfers refused)
 ├─ withdraw(w, ecdsaSig, pqSig)   callable by anyone; authority comes from the two signatures
 └─ views: balanceOf, withdrawalDigest, withdrawalPqMessage, immutables, nonce
```

Measured sizes (runtime bytecode):

| Contract | Size |
|---|---|
| QuantumVault | 5,440 B |
| QuantumVaultFactory | 8,725 B (initcode 37,661 B, under the 49,152 B limit) |
| QyronKeyRegistry | 3,894 B |
| MLDSA44Verifier | 24,032 B |
| Key blob (per key) | 20,545 B |

## Withdrawal checks, in order (`QuantumVault.withdraw`)
1. `block.timestamp <= w.deadline`, else `Expired`.
2. `w.nonce == nonce`, else `BadNonce`.
3. `w.amount > 0`, else `ZeroAmount`. The recipient must not be zero and must not be the vault itself (`BadRecipient`).
4. The asset must be ETH (`address(0)`) or the vault's single supported token (`UnsupportedAsset`). The balance must be sufficient (`InsufficientBalance`).
5. ECDSA: the signature is exactly 65 bytes, low-s, `v ∈ {27, 28}`, and `ecrecover(EIP-712 digest) == owner` (`InvalidClassicalSignature`).
6. `pkBlob.codehash == pkBlobCodeHash`, stored at construction (`KeyDataMismatch`).
7. `verifier.verify(pkBlob, pqMessage(w, chainid, this), pqSig)` inside try/catch. A revert or `false` gives `InvalidPostQuantumSignature`.
8. `nonce = w.nonce + 1`. This happens **before** any external call.
9. Transfer:
   - ETH: a low-level call; on failure, `TransferFailed`.
   - Token: `transfer`. The call must return nothing or `true`. Both the vault's balance decrease and the recipient's balance increase must equal `amount`, otherwise `UnsupportedTokenBehavior`.
10. Emit `Withdrawn(asset, recipient, amount, nonce)`.

`nonReentrant` guards every state-changing function.

The authorization encodings are normative in `docs/WITHDRAWAL_AUTHORIZATION_SPEC.md`. In summary, both signatures bind:
- chain ID;
- vault;
- asset;
- recipient;
- amount;
- nonce;
- deadline.

## Architecture decisions

### ADR-1: Derive the verifier key blob on-chain, not from the client
- **Context.** The Fireblocks verifier consumes a 20,545-byte prepared key (`tr`, NTT(t1·2^13), ExpandA). If a client supplied it, the contract would have to trust that `blob == prepare(pk)`. A mismatched blob could make the verifier accept signatures that no ML-DSA key produced (THREAT_MODEL T-BLOB).
- **Decision.** `QyronKeyRegistry.prepare(pk)` computes the blob in EVM:
  - `tr` uses SHAKE256 through the pinned Keccak helper.
  - `t1hat` uses an assembly NTT.
  - `Ahat` uses ExpandA through SHAKE128 rejection sampling.
  - The registry then deploys the blob by CREATE2 with salt `keccak256(pk)`.

  Each vault stores the blob address and its code hash, and re-checks the hash on every withdrawal.
- **Evidence.** `KeyRegistry.t.sol` shows the on-chain blob is byte-identical to the TS `prepareVerifierKeyBlob` for the engine key and for 5 NIST ACVP keys. The web app re-derives the blob locally after creation and compares the deployed code.
- **Cost.** About 10.98M gas the first time a key is registered. Re-registering an existing key is deduplicated, about 3.4k gas for the lookup.

### ADR-2: Proof of possession at vault creation
- **Context.** Registering someone else's public key would create a vault that the registrant cannot spend from.
- **Decision.** `createVault` requires an ML-DSA-44 signature over:
  - the domain tag;
  - version 1;
  - operation 2;
  - chain ID;
  - factory;
  - owner (`msg.sender`);
  - `keccak256(pk)`;
  - the owner's vault index.

  The index makes each proof single-use per owner.
- **Limit.** PoP shows that someone can sign with the key. It does **not** show the key came from an honest KeyGen seed (see ADR-3).

### ADR-3: Degenerate keys — what is enforceable on-chain
- **Context.** A crafted public key with t1 coefficients concentrated at extreme values can make signatures forgeable without the secret key (THREAT_MODEL T-PQ-DEGEN).
- **Enforced on-chain.**
  - Exact length (1,312 B).
  - A centred-lift floor: at least 512 of the 1,024 t1 coefficients must have |centred(t1·2^13)| > γ2, otherwise `DegeneratePublicKey`. Honest keys pass with overwhelming probability (about 97.7% of coefficients qualify).
  - The PoP from ADR-2.
- **Not enforceable on-chain.** That the key was produced by `KeyGen(seed)`. This would need a zero-knowledge proof of KeyGen, which is out of scope.
- **Mitigation.** The engine's private key *is* the seed, and the app only registers keys it derived itself.
- **Residual impact.** Self-harm only. A user who registers a dishonest key lowers their own vault to ECDSA-only security. Per-vault isolation means other vaults are unaffected.
- **Status.** This residual risk is a documented **blocker for public deposits** until reviewed.

### ADR-4: No admin, no upgrade, no recovery
There is:
- no owner role;
- no proxy;
- no pause;
- no rescue or sweep;
- no key rotation;
- no guardian recovery.

Any of these would be a path that skips one of the two signatures. Losing the ML-DSA key or the wallet key locks the funds permanently. This is documented to the user and acknowledged in the creation wizard.

### ADR-5: Contract-level alpha restriction
- **Context.** The project requires that public deposits stay disabled until an independent review. A frontend flag is not a control.
- **Decision.**
  1. The factory's `isAlphaCreator` allowlist is set only in the constructor and has no setter.
  2. Each vault accepts deposits only from its owner, under immutable ETH and token caps.
  3. `receive()` reverts.
- **Consequence.** Opening to the public means deploying a new factory after review. There is no switch to flip.
- **Residual.** ETH can still be force-sent by `selfdestruct` or as a coinbase reward. Such ETH is accounted in `balanceOf` and can be withdrawn by the owner. It cannot be prevented at the protocol level.

### ADR-6: One optional ERC-20, fixed at factory deployment
- **Change.** Phases 1–2 assumed ETH only. Phase 3 adds a single, explicitly supported token, fixed per factory. It is `address(0)` if there is none.
- **Enforcement.**
  - Deposits and withdrawals require exact balance deltas, which rejects fee-on-transfer and rebasing-down tokens.
  - Return values must be absent or `true`.
  - Unsolicited token transfers to the vault are withdrawable, because the balance is read live.
- **Trust assumption.** The supported token must be an honest, non-rebasing, non-reentrant ERC-20. Its choice is a deployment-time decision reviewed in `docs/MAINNET_READINESS_CHECKLIST.md`.
- **Constraint.** The $QYRON token is **not** configured and must not be until its contract is confirmed (AGENTS.md).

### ADR-7: Anyone may submit a withdrawal
`withdraw` has no `msg.sender` check, so a relayer or any third party can pay the gas. Front-running is harmless: the recipient, amount and nonce are fixed by both signatures, so a front-runner can only perform the exact authorized withdrawal. This is tested in forge (`test_front_running_cannot_redirect_funds`) and in E2E (relayed submission).

## Hybrid security property
Assume the two signature schemes are independent. Then an attacker must break **both** to move funds:
- the owner's secp256k1 key (classically or with a quantum computer);
- the ML-DSA-44 key (category 2).

Quantum compromise of ECDSA alone is insufficient. So is theft of the ML-DSA seed alone.

## Future public factory — design work only

The existing alpha factory has a constructor-only creator mapping and each vault has immutable caps and owner-only deposits. It cannot be opened through configuration, a frontend switch or an admin setter. A public release requires a **new reviewed factory deployment**. This session makes no contract or cryptographic change.

Required design decisions and work:

1. **Public creation policy.** Specify permissionless enrollment, or another explicit access policy, in a new factory. Preserve owner-bound ML-DSA proof of possession, its chain/factory/index domain, on-chain key-blob derivation, code-hash binding, and isolated vault ownership. Decide public cap parameters and whether deposits remain owner-only. Making vault creation public does not require accepting third-party deposits. Keep ETH-only scope unless token support gets its own review.
2. **Key provenance (QF-01 / ADR-3).** Independent cryptographic review must resolve the residual risk from crafted public keys. A proof of possession and the centred-lift enrollment policy do not prove honest KeyGen. Decide whether the residual can be accepted with accurate disclosure or whether a separately specified and audited proof-of-KeyGen mechanism is necessary. No such mechanism is implemented, and the current mitigation must not be described as a full provenance proof.
3. **Public adversarial surface and assurance.** Review malicious permissionless enrollment, registry gas/storage growth, transaction limits, index/replay behavior and griefing costs. Independently audit the full factory/registry/vault/verifier/signing and backup flows, including third-party dependencies; extend invariants and adversarial tests for the new access/cap policy. Existing alpha tests are evidence, not a public-release audit.
4. **Release and migration.** Publish verified new runtime/source identities and an authenticated frontend manifest, refresh the threat model, establish a confirmed security contact and incident process, and obtain explicit public-launch approval. Existing alpha vaults stay immutable; any voluntary migration uses normal dual-signature withdrawal and an owner deposit into a new vault. There is no admin sweep, automatic migration, recovery bypass or way to open the alpha factory.

Deployment of the restricted developer alpha and approval of any future public launch are separate decisions. No public deposits are authorized by the Phase 7 preflight.
