# QYRON Withdrawal Authorization — v1

Status: **normative** for Phase 3. Implementations:
- TypeScript: `packages/crypto/src/authorization.ts`
- Solidity: `contracts/src/QyronWithdrawalAuth.sol`

Cross-language vectors: `contracts/test/fixtures/auth_vectors.json`, checked by `contracts/test/WithdrawalAuth.t.sol`.

## 1. Withdrawal intent

| Field | Type | Meaning |
|---|---|---|
| chainId | uint256 | Must equal `block.chainid` (4663 on Robinhood Chain mainnet) |
| vault | address | Must equal the verifying vault, `address(this)` |
| asset | address | `0x0000…0000` = native ETH (the only asset in the MVP) |
| recipient | address | Non-zero |
| amount | uint256 | Wei, > 0 |
| nonce | uint256 | Must equal the vault's current nonce; the vault increments it on success |
| deadline | uint256 | Unix seconds; valid while `block.timestamp <= deadline` |

Protocol identity, version and operation type are constants of the encoding, not caller input.

## 2. Post-quantum half (ML-DSA-44)

The ML-DSA-44 key signs **exactly these 320 bytes**: Solidity `abi.encode` of ten static words. There are no dynamic types and no packing, so there is no ambiguity.

| Word | Bytes | Value |
|---|---|---|
| 0 | 0–31 | `bytes32("QYRON.QuantumVault.PQAuth")`: ASCII `5159524f4e2e5175616e74756d5661756c742e50514175746800000000000000` (25 ASCII bytes + 7 zero bytes) |
| 1 | 32–63 | protocol version = 1 |
| 2 | 64–95 | operation = 1 (`WITHDRAW`) |
| 3 | 96–127 | chainId |
| 4 | 128–159 | vault (left-padded address) |
| 5 | 160–191 | asset |
| 6 | 192–223 | recipient |
| 7 | 224–255 | amount |
| 8 | 256–287 | nonce |
| 9 | 288–319 | deadline |

Signing mode: FIPS 204 **ML-DSA.Sign, external interface, pure (no pre-hash), empty context string**. The signer and the on-chain verifier both form `M' = 0x00 ‖ 0x00 ‖ M`. No pre-hash mode is used, so HashML-DSA rules do not apply. Signing is **hedged** (FIPS 204 default randomized). Deterministic signing is used only for test fixtures.

Domain separation:
- Word 0 is a QYRON-specific tag.
- Words 1–2 carry the version and operation.
- Words 3–4 bind chain and vault.

A QYRON PQ key must be used **only** for QYRON authorizations. Future operations (for example, key rotation) must use a different operation code. Future format changes must increment the version.

## 3. Classical half (ECDSA via EIP-712)

- Domain: `EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)` with name `"QYRON Quantum Vault"`, version `"1"`, `chainId`, `verifyingContract = vault`.
- Type: `Withdrawal(uint8 operation,address asset,address recipient,uint256 amount,uint256 nonce,uint256 deadline)` with `operation = 1`.
- Digest: `keccak256(0x1901 ‖ domainSeparator ‖ structHash)`.

The EIP-712 digest and the PQ message are built from the same intent fields. A valid withdrawal therefore requires both signatures over the **same** chain, vault, asset, recipient, amount, nonce and deadline. **EIP-712/ECDSA provides no post-quantum security.** It is the classical factor of a hybrid.

Phase 3 must reject malleable ECDSA signatures: high-s values and `v ∉ {27, 28}`.

## 4. Verification rules the vault must apply (Phase 3)

1. `deadline >= block.timestamp`, else revert.
2. `nonce == storedNonce`, else revert. Increment the nonce **before** the external value transfer (checks-effects-interactions).
3. The ECDSA signature recovers the vault owner from the EIP-712 digest.
4. `EXTCODEHASH(pkBlob) == registeredBlobCodeHash`, then `MLDSA44Verifier.verify(pkBlob, pqMessage, pqSig) == true`. A revert counts as rejection.
5. Both checks are mandatory. There is no fallback path, admin override or emergency bypass.

## 5. Address handling (TypeScript)

Addresses are accepted all-lowercase, all-uppercase, or mixed-case with a valid EIP-55 checksum. A mixed-case address with a bad checksum is rejected, since it is likely a typo. Encoding is case-independent.

## 6. Test vectors

`auth_vectors.json` holds 8 intents: a base case plus extremes, including `amount = nonce = 2^256−1`, `deadline = 1`, all-ones recipient and `chainId = 1`. For each it gives the expected 320-byte message and EIP-712 digest. Base intent (vector 0):

```
chainId   4663
vault     0x5FbDB2315678afecb367f032d93F642f64180aa3
asset     0x0000000000000000000000000000000000000000
recipient 0x70997970c51812Dc3a010c55dfb501E0f2a0b4fd
amount    1000000000000000
nonce     7
deadline  1800000000
```
