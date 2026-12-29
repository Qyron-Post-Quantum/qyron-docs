# Technical reference

Specifications and measurements, mostly written during the V1 Quantum Vault phases (December 2026). They are kept as written, so some describe earlier states, for example "not deployed" or "public deposits disabled". For current status, see [../STATUS.md](../STATUS.md).

| Document | Topic |
|---|---|
| [WITHDRAWAL_AUTHORIZATION_SPEC.md](WITHDRAWAL_AUTHORIZATION_SPEC.md) | Dual-signature authorization encoding (normative for V1; same construction in Treasury+) |
| [CRYPTOGRAPHY_ENGINE.md](CRYPTOGRAPHY_ENGINE.md) | ML-DSA-44 engine design and tests |
| [KEY_BACKUP_FORMAT.md](KEY_BACKUP_FORMAT.md), [KEY_BACKUP_AND_RECOVERY.md](KEY_BACKUP_AND_RECOVERY.md) | Encrypted backup format and recovery |
| [VAULT_ARCHITECTURE.md](VAULT_ARCHITECTURE.md), [PUBLIC_VAULT_ARCHITECTURE.md](PUBLIC_VAULT_ARCHITECTURE.md) | V1 vault and public factory |
| [PASSPORT_ANCHOR_SPEC.md](PASSPORT_ANCHOR_SPEC.md) | Agent Passport record format, rules and limits (current, 2026-12-29) |
| [CHAIN_COMPATIBILITY.md](CHAIN_COMPATIBILITY.md) | Robinhood Chain (ArbOS) opcode and precompile checks |
| [THREAT_MODEL.md](THREAT_MODEL.md), [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) | Threats and residual risks |
| [GAS_REPORT.md](GAS_REPORT.md), [BENCHMARK_RESULTS.md](BENCHMARK_RESULTS.md) | Measured gas and latency |

Paths such as `research/…`, `apps/…` and `pnpm --filter …` refer to QYRON's private development repository. That evidence is not published. Measurements are as recorded; estimates are labelled as estimates.
