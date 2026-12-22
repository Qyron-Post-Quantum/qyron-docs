# QYRON Encrypted Key Backup — Format v1

Implementation: `packages/crypto/src/backup.ts`. Tests: `packages/crypto/tests/backup.test.ts`.

## Plaintext

The 32-byte **FIPS 204 KeyGen seed ξ**. The public key and expanded secret key are re-derived on restore. The restored public key must match the recorded fingerprint, else `KEY_MISMATCH`.

## JSON envelope

```json
{
  "format": "qyron-pq-key-backup",
  "version": 1,
  "algorithm": "ML-DSA-44",
  "keyFormat": "fips204-keygen-seed",
  "publicKeyFingerprint": "0x<32-byte keccak256(pk)>",
  "kdf": { "name": "argon2id", "memoryKiB": 65536, "iterations": 3, "parallelism": 1, "salt": "0x<16 bytes>" },
  "cipher": { "name": "AES-256-GCM", "iv": "0x<12 bytes>" },
  "ciphertext": "0x<32-byte encrypted seed || 16-byte GCM tag>"
}
```

## Cryptography

- **KDF:** Argon2id (RFC 9106), via `@noble/hashes` (independently audited). Password is Unicode NFC-normalised, then UTF-8 encoded. Output is 32 bytes.
  - Default parameters are m = 64 MiB, t = 3, p = 1. That is above the OWASP minimum of m = 19 MiB, t = 2.
  - Measured cost is 0.40–0.43 s median in Node 20 and about 0.38 s in headless Chrome 158 on an Apple M5.
- **Why Argon2id rather than PBKDF2:** Argon2id is memory-hard and resists GPU/ASIC guessing far better. A pure-JS implementation is fast enough (measured), so the Web Crypto PBKDF2 compatibility advantage is not needed.
- **Cipher:** AES-256-GCM via Web Crypto `crypto.subtle`, with a fresh 96-bit random IV and 128-bit random salt per backup, both from `crypto.getRandomValues`.
- **Associated data:** the JSON array `[format, version, algorithm, keyFormat, fingerprint, kdf.name, memoryKiB, iterations, parallelism, salt, cipher.name, iv]`, with hex lowercased. Modifying **any** metadata field causes authentication failure.

## Validation of untrusted backups (before any KDF work)

| Check | Error |
|---|---|
| Input string > 4,096 bytes, invalid JSON, missing or extra fields, wrong `format` | `BACKUP_MALFORMED` |
| `version != 1` | `UNSUPPORTED_VERSION` |
| algorithm, key format, KDF or cipher other than listed | `UNSUPPORTED_ALGORITHM` |
| `memoryKiB < 19456` or `iterations < 2` (too weak) | `UNSAFE_KDF_PARAMS` |
| `memoryKiB > 262144` (256 MiB) or `iterations > 10` (resource-exhaustion DoS), or `parallelism != 1` | `UNSAFE_KDF_PARAMS` |
| Bad hex or wrong length of fingerprint, salt, IV or ciphertext | `INVALID_ENCODING` / `INVALID_LENGTH` |
| Wrong password, or tampered ciphertext, tag or metadata | `BACKUP_DECRYPTION_FAILED` |
| Decrypted seed does not reproduce the fingerprinted public key | `KEY_MISMATCH` |

Creation requires a password of at least 12 characters.

## Handling rules
- Backups are produced and consumed locally. QYRON never uploads them; the user stores the file.
- Passwords and decrypted seeds are never logged. Buffers are zeroed after use on a best-effort basis (see CRYPTOGRAPHY_ENGINE.md, "Memory").
- Backup strength is bounded by password strength. Argon2id raises the cost of offline guessing but cannot rescue a weak password.
