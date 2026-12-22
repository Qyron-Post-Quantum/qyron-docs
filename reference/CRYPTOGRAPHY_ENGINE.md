# QYRON Cryptography Engine (`@qyron/crypto`)

Location: `packages/crypto`. It is browser-first TypeScript with no backend and no Node built-ins in `src/`.

## Public API (`src/index.ts`)

| Area | Exports |
|---|---|
| Parameters | `ALGORITHM` (`'ML-DSA-44'`), `SEED_BYTES` 32, `PUBLIC_KEY_BYTES` 1312, `SIGNATURE_BYTES` 2420, `VERIFIER_KEY_BLOB_BYTES` 20545 |
| Keys | `generateKeyPair()`, `keyPairFromSeed(seed)`, `assertKeyBinding(seed, pk)`, `validatePublicKey(pk)`, `isDegeneratePublicKey(pk)`, `publicKeyFingerprint(pk)` (keccak256, equal to Solidity's), `decodeT1` |
| Signatures | `signMessage(seed, msg, {deterministic?})`, `verifySignature(pk, msg, sig)` |
| Authorization | `encodePqAuthorizationMessage(intent)`, `withdrawalTypedData(intent)`, `withdrawalEip712Digest(intent)`, `signWithdrawalPq(seed, intent)`, `verifyWithdrawalPq(pk, intent, sig)`, `validateIntent` |
| Backup | `createKeyBackup(kp, password, kdf?)`, `parseKeyBackup(json)`, `restoreKeyBackup(json, password)`, `DEFAULT_KDF`, `KDF_LIMITS` |
| EVM | `prepareVerifierKeyBlob(pk)`, the data-contract code for `MLDSA44Verifier` |
| Errors | `QyronCryptoError` with a stable `code` (see `src/errors.ts`) |
| Bytes | `toHex`, `fromHex` (strict), `randomBytes` (CSPRNG only), `wipe` |

The layout is flat (one file per concern) rather than one directory per concern. Each concern is a single small module, and a single algorithm is supported.

## Design decisions
1. **The private key is the 32-byte KeyGen seed ξ** (a FIPS 204-permitted format). Re-running KeyGen on every load proves the public key is honestly generated. That is the only complete defence against key-free-forgeable degenerate keys (vendored verifier SAFETY.md §3.1). The 2,560-byte expanded secret key exists only during `signMessage` and is zeroed afterwards.
2. **Signing mode** is ML-DSA-44 external/pure with an empty context and hedged randomness, matching the on-chain verifier exactly.
3. **Verify semantics:** a wrong-length public key or signature throws `INVALID_LENGTH`, since malformed input is a caller error. A well-formed but invalid signature returns `false`.
4. **Key import** happens only through an encrypted backup of the seed. There is deliberately no import of raw public keys or expanded secret keys.
5. **The key blob** is a TypeScript port of upstream `prepare.py`. It is validated by on-chain acceptance of NIST and engine signatures, by an NTT ring-homomorphism test, by canonical-coefficient and tr checks, and by refusing degenerate keys.
6. **Randomness** comes only from `crypto.getRandomValues`. The engine throws `RANDOMNESS_UNAVAILABLE` and never falls back to anything else.

## Memory and secret-erasure limitations
JavaScript gives no guarantee that secrets are erased:
- The GC may copy buffers.
- JIT compilers and engine internals may retain values.
- Strings (including passwords) are immutable and cannot be wiped.

The engine zeroes the expanded secret key, derived AES key bytes, the password byte encoding and decrypted seeds on a best-effort basis. Callers should:
- keep the seed in memory only while needed;
- never put it in `localStorage`, logs, analytics or network requests;
- prefer re-deriving it from the encrypted backup each session.

`@noble/post-quantum` does not claim constant-time execution. Signing must stay on the user's own device and must never be exposed as a remote oracle.

## Browser compatibility (demonstrated)
`pnpm --filter @qyron/crypto browser-bundle` does two things:
- It bundles the engine with esbuild for `platform: browser`. That build fails on any Node built-in.
- It runs a smoke test in headless Chrome over `http://127.0.0.1`, a secure context: keygen, sign, verify (valid and tampered), EIP-712 digest, key blob, backup and restore through `crypto.subtle`, and wrong-password rejection.

Result: **ok**, a 68.7 KB minified bundle (`research/benchmarks/browser-latest.json`).

## Tests (`pnpm --filter @qyron/crypto test`)

| File | Covers |
|---|---|
| `tests/acvp.test.ts` | NIST ACVP ML-DSA-44: keyGen (25), sigGen byte-exact (60), sigVer verdicts (30) |
| `tests/keys-signatures.test.ts` | key generation, seed round trip, binding, invalid and degenerate keys, wrong parameter set; signature acceptance, flips, truncation, oversize, wrong key, malformed hints |
| `tests/authorization.test.ts` | determinism, every field bound, operation and domain separation, invalid intents, EIP-55, ECDSA recovery |
| `tests/backup.test.ts` | round trip (default and floor params), wrong password, ciphertext, tag and metadata tampering, schema, version, algorithm and KDF bounds |
| `tests/evmKeyBlob.test.ts` | blob size, prefix and tr; NTT homomorphism; canonical coefficients; refusals |

EVM interop is tested in `contracts/test/` against fixtures produced by `pnpm --filter @qyron/crypto fixtures`.
