# Benchmark Results

Raw outputs:
- `research/benchmarks/crypto-latest.json`
- `research/benchmarks/onchain-latest.json`
- `research/benchmarks/browser-latest.json`

Every value is labeled **M** (measured in this repo) or **E** (estimate).

## Environment
- Apple M5 (10 cores, 16 GiB), macOS 26.5 (Darwin 25.5.0 arm64)
- Node v20.20.2; headless Chrome 158
- Foundry 1.10.1, solc 0.8.30 (via-IR, optimizer 10,000 runs, `evm_version = osaka`); Anvil 1.10.1 (`--hardfork osaka`)
- `@noble/post-quantum` 0.7.1, `@noble/hashes` 2.4.0, viem 2.58.10
- Date: 2026-12-08

Method: single thread, `performance.now()` wall time, warm-up then N iterations, reporting median and p95. Gas comes from Foundry `gasleft()` deltas (execution only) and from Anvil receipts (full transactions). Mainnet figures come from read-only `eth_estimateGas` with state overrides; nothing was broadcast.

## Client cryptography (Node 20, M)

| Operation | N | Median | p95 |
|---|---|---|---|
| ML-DSA-44 key generation | 200 | 0.83 ms | 1.04 ms |
| Sign withdrawal (KeyGen from seed + hedged sign) | 200 | 4.56 ms | 14.86 ms |
| Verify withdrawal locally | 200 | 0.92 ms | 1.92 ms |
| PQ authorization encoding (320 B) | 2000 | 0.006 ms | 0.010 ms |
| EIP-712 digest | 2000 | 0.053 ms | 0.068 ms |
| Verifier key-blob preparation | 50 | 0.52 ms | 0.72 ms |
| Backup encrypt (Argon2id 64 MiB, t=3) | 10 | 428 ms | 825 ms |
| Backup restore (Argon2id 64 MiB, t=3) | 10 | 404 ms | 450 ms |

The p95 for signing reflects ML-DSA's rejection-sampling loop, which is expected.

Headless Chrome 158, one run each (M): keygen 5.7 ms (first call includes JIT warm-up), sign 7 ms, verify 0.8 ms, backup 379 ms, restore 394 ms. Chrome ran with `--virtual-time-budget`, which may distort timers, so treat these as indicative.

Web Workers: every operation except Argon2id is under 15 ms. Argon2id uses noble's async variant, which yields to the event loop every 50 ms. A worker is not justified by these measurements. Re-evaluate on low-end mobile in Phase 5.

## Sizes (M)

| Item | Bytes |
|---|---|
| Public key | 1,312 |
| Private key as stored (KeyGen seed ξ) | 32 |
| Expanded secret key (derived on demand, never stored) | 2,560 |
| Signature | 2,420 |
| PQ authorization message | 320 |
| Encrypted backup JSON | 493 |
| Verifier key blob (per user, on-chain code) | 20,545 |
| Browser bundle of the whole engine (minified) | 68,659 |
| Keccak-f[1600] helper runtime | 21,622 |
| MLDSA44Verifier runtime / initcode | 24,032 / 24,252 |
| `verify()` calldata | 2,916 |

## EVM gas

| Item | Gas | Source |
|---|---|---|
| `verify()` execution (cold, 320-byte message) | **1,310,940** | M, Foundry |
| `verify()` full tx (intrinsic + calldata), Anvil | **1,367,852** | M, Anvil receipt |
| `verify()` full tx, **Robinhood mainnet node** `eth_estimateGas` | **1,396,644** | M, live node, block 133,166,761 |
| of which L1 data component (NodeInterface) | 16,637 | M, live node |
| Helper deploy tx | 4,716,316 | M, Anvil |
| Verifier deploy tx | 5,175,028 | M, Anvil |
| Key-blob deploy tx (one per user key) | 4,434,663 | M, Anvil |
| L1 data component of the three deploys (~66.5 KB) | ≈ 379,000 | **E**, scaled from the observed 5.7 L1-gas per calldata byte |
| Vault contract deploy (Phase 3, not written yet) | ≈ 2,000,000 | **E**, upper-bound guess |
| Full protected withdrawal (verify + ECDSA + nonce + transfer) | ≈ 1,460,000 | **E**, Phase 3 will measure |

## Cost (E)

Inputs: gas price 20,246,000 wei (0.0202 gwei, observed `eth_gasPrice`) and ETH = IDR 26,184,545 (CoinGecko `simple/price`, 2026-12-08 15:21 UTC).

| Item | ETH | IDR | IDR at 10× gas price |
|---|---|---|---|
| One verify tx (measured gas) | 0.0000283 | 740 | 7,404 |
| Helper + verifier + 1 key blob (+L1 est.) | 0.000298 | 7,796 | 77,957 |
| Total initial deployment incl. vault (est.) | 0.000338 | 8,856 | 88,560 |
| One protected withdrawal (est.) | 0.0000296 | 774 | 7,740 |
| Per-user key registration (blob) | 0.0000898 | 2,351 | 23,510 |
| Deploy + 5 deposits + 5 withdrawals (est.) | 0.000492 | 12,885 | 128,850 |

**Budget evaluation:** at current prices, the whole Phase 7–8 on-chain plan costs about IDR 13,000. That is about 4% of the IDR 300,000 budget, and still under half the budget at 10× gas prices.

Not included:
- Bridging ETH from Ethereum L1, or the exchange fees for acquiring ETH on Robinhood Chain. These can exceed the on-chain costs and should be priced before Phase 7.
- Optional paid RPC (not needed; the free public RPC worked).
- Hosting on the existing VPS.

## Limitations
- One machine. No mobile or low-end measurements yet.
- Anvil's Osaka gas schedule approximates ArbOS 61. The mainnet `eth_estimateGas` is the authoritative full-tx figure, but it is an estimate and includes estimator padding.
- L1 data fees vary with Ethereum blob prices. The deploy L1 component is extrapolated, not measured.
- Re-run with `pnpm --filter @qyron/crypto bench`, `pnpm --filter @qyron/crypto bench:onchain` and `pnpm --filter @qyron/crypto browser-bundle`.
