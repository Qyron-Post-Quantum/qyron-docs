# Gas Report (Phases 3 and 6)

## Phase 6 revalidation — 2026-12-08, 16:38–16:39 UTC

These are fresh measurements, distinct from the historical Phase 3 evidence below. Public network access used only read-only JSON-RPC methods. Local transactions used randomly selected isolated Anvil ports in the 18,545–20,544 range, never GPUfy's 8545. Expenditure: IDR 0.

Evidence: `research/phase6/verifier-gas.json`, `vault-gas.json`, `gas-revalidation.json`, their run logs, and the read-only reproduction script `research/phase6/revalidate-gas.mjs`. The two existing benchmark commands completed successfully; the supplemental deployment/limit probe completed in **5.093 seconds**. Individual benchmark wall-clock durations were not instrumented and are not claimed. Initial sandbox invocation failed to create tsx's local IPC socket; the successful reruns used approved sandbox escalation.

### Current chain configuration

- Observed chain ID: **4663**; client `nitro/v3.13.0-rc.9+b72783f-20261116T155937Z/linux-amd64/go1.27.3`.
- Block 133,213,179: header gas limit **2^50**, base fee 20,044,000 wei. The header is an Arbitrum representation, not usable per-transaction capacity.
- `ArbGasInfo.getGasAccountingParams()`: speed limit **7,000,000 gas/s**, gas pool **32,000,000**, per-transaction gas limit **32,000,000**.
- Observed `eth_gasPrice`: 20,212,000 wei during vault estimates, 20,020,000 wei during deployment estimates; priority fee **0**.
- Official documented code/initcode limits remain **96 KB / 192 KB**. This session did not attempt boundary deployments. The verifier runtime is **24,032 bytes**, helper runtime **21,622 bytes**, factory runtime **8,725 bytes**, and factory initcode including the ETH-only constructor arguments **37,885 bytes**, all within the smaller Ethereum limits too.

Official sources rechecked: [network configuration](https://docs.robinhood.com/chain/connecting/), [contract limits and chain differences](https://docs.robinhood.com/chain/differences-from-ethereum/), [fee model](https://docs.robinhood.com/chain/gas-and-fees/). Public RPC is rate limited and is not recommended for production. The fee model bundles L2 execution and L1 data charges in the gas estimate.

### Fresh full-transaction measurements and read-only estimates

| Operation | Local Anvil gas used | Mainnet `eth_estimateGas` |
|---|---:|---:|
| Keccak helper deploy | 4,716,316 | 4,796,516 |
| Standalone verifier deploy (diagnostic; factory already embeds one) | 5,175,028 | 5,302,261 |
| Factory deploy (includes verifier and registry) | 7,983,339 | **8,207,733** (ETH-only config) |
| createVault, new key | 13,542,921 | **13,695,502** |
| createVault, existing key | 2,600,008 | not re-estimated |
| depositETH | 25,572 | **29,679** |
| withdraw ETH, first | 1,414,489 | **1,471,160** |
| withdraw ETH, subsequent | 1,398,751 | not re-estimated |
| withdraw token (local compatibility only) | 1,429,297 | not re-estimated; disabled for alpha |

Every mainnet simulation above returned successfully. The real node accepted the valid ML-DSA-44 signature and rejected the same signature over a tampered message. Standalone verifier verification estimated **1,411,910 gas**. State overrides supplied exact locally deployed runtime bytecode, with funded synthetic sender and fresh equivalent vault state; no deployed mainnet vault or actual signed mainnet transaction was measured. The factory creation probe used one synthetic approved creator, cap **0.001 ETH**, token address zero and token cap zero. This is a proposed configuration, not an operator-approved deployment.

Gas can vary with key/signature bytes, calldata compression, fee conditions, compiler configuration, and state. The differences from the prior 13.65M creation / 1.44M withdrawal estimates are recorded rather than treated as regressions in execution correctness. The largest operation remains below 43% of the observed 32M transaction limit.

### L1 data component: newly observed, not assumed zero

Fresh `NodeInterface.gasEstimateComponents` responses reported **43,584 gas** for creation and **30,558 gas** for withdrawal; standalone verification reported **30,766 gas**, at `l1BaseFeeEstimate = 12,314,669 wei`. `ArbGasInfo.getL1BaseFeeEstimate()` independently returned that nonzero L1 base fee. The deposit split failed and is recorded as `null`, not zero. These observations resolve the prior zero-only observation for creation and withdrawal; they do not establish that missing components are free.

The NodeInterface total estimate does not execute the overridden contracts faithfully (e.g. standalone verifier total 126,089 while direct `eth_estimateGas` is 1,411,910). Use direct transaction estimates for budgeting and the NodeInterface L1 split only as supporting data. Exact serialized signed transaction costs, compression and final receipts remain unverified until an explicitly approved Phase 7/8 transaction. Re-estimate each exact transaction immediately before any approved broadcast.

### Conservative proposed deployment and developer cycle budget

Costs below are **estimates**, using 20,212,000 wei/gas and CoinGecko ETH/IDR **25,966,163** at 16:38 UTC. Using one price across rows makes the comparison reproducible. Price multipliers are stress scenarios, not forecasts.

| Scope | Gas basis | 1× IDR estimate | 10× IDR stress estimate |
|---|---:|---:|---:|
| Helper + factory deployment | **13,004,249** | **6,825** | **68,250** |
| One new vault | 13,695,502 | 7,188 | 71,878 |
| One ETH deposit | 29,679 | 16 | 156 |
| One ETH withdrawal | 1,471,160 | 772 | 7,721 |
| Deployment + one new vault + one deposit + two withdrawals | **29,671,750** | **15,573** | **155,726** |

Do not add standalone verifier deployment again: the factory deploys it internally. The full developer cycle is about **0.000599725411 ETH** in gas at 1×. Reserving **10× fees plus a further 25% contingency** gives **IDR 194,657** (about **0.00749657 ETH**). Reserving another **0.001 ETH** for refundable developer-owned vault principal adds about **IDR 25,966**, leaving approximately **IDR 79,377** of the IDR 300,000 maximum for acquisition/bridging and price movement. Principal is capital at risk, not already spent gas. Nothing has been spent or funded in this session.

This is a conservative planning envelope, not a guarantee: bridge/acquisition fees have not been quoted, exact operator addresses are unknown, and gas/FX can move. Phase 7 must obtain an actual funding-route quote, repeat exact ETH-only initcode simulations and enforce a total spend ceiling before approval. If those costs exceed the remaining budget, stop. No paid service is required for these checks.

### Reproduction

```bash
pnpm --filter @qyron/crypto bench:onchain
pnpm --filter @qyron/crypto bench:vault
node research/phase6/revalidate-gas.mjs
```

The first two commands send transactions only to their own temporary local Anvil nodes. Their mainnet requests and the supplemental script are read-only. Mainnet deployment, funding, token launch and public deposits remain unapproved.

---

## Historical Phase 3 measurements (preserved)

All gas figures are **measured**. All costs are **estimates**: they depend on the gas price and the ETH/IDR rate at the time stated.

Sources:
- `research/benchmarks/vault-latest.json` (`pnpm --filter @qyron/crypto bench:vault`);
- `research/e2e/lifecycle-receipts.json` (Playwright lifecycle on Anvil);
- `contracts/test/VaultGas.t.sol`.

Nothing was deployed and no transaction was broadcast to any public network. The mainnet figures come from read-only `eth_call` and `eth_estimateGas` calls with state overrides on the Robinhood Chain mainnet RPC.

## Measurement conditions
- **Local:** full transactions on Anvil (Foundry 1.10, `--hardfork osaka`, chain ID 4663).
- **Mainnet node:** `https://rpc.mainnet.chain.robinhood.com`, block 133,201,682, 2026-12-08 16:19 UTC.
  - The exact runtime bytecode from the local run was injected via state overrides.
  - The vault, factory and blob state was set to the equivalent of a fresh vault.
  - `eth_call` succeeded for every operation estimated.
- **Gas price:** 20,056,000 wei (0.020056 gwei), from `eth_gasPrice`.
- **ETH/IDR:** 26,000,955, from the CoinGecko public `simple/price` endpoint at the same time.

## Full-transaction gas

| Operation | Local Anvil (measured) | Mainnet node `eth_estimateGas` | Calldata |
|---|---|---|---|
| Factory deploy, one-time (includes verifier + registry) | 7,983,339 | not estimated | n/a |
| `createVault`, new key (on-chain blob derivation + deploy) | 13,544,488 | 13,653,151 | 3,876 B |
| `createVault`, existing key (deduplicated) | 2,598,716 | not estimated | 3,876 B |
| `depositETH` | 25,572 | 27,971 | 4 B |
| ERC-20 `approve` | 44,117 | not estimated | n/a |
| `depositToken` | 62,285 | not estimated | n/a |
| `withdraw` ETH, first (cold nonce slot) | 1,415,775 | 1,441,656 | 2,820 B |
| `withdraw` ETH, subsequent | 1,398,193 | n/a | 2,820 B |
| `withdraw` token | 1,427,178 | not estimated | about 2,820 B |

The E2E lifecycle receipts on Anvil (chain 31337) agree:

| Operation | Gas |
|---|---|
| createVault | 13,544,823 |
| depositETH | 25,572 |
| depositToken | 61,227 |
| withdraw ETH | 1,416,694 |
| withdraw token | 1,427,296 |

The withdrawal cost is dominated by `MLDSA44Verifier.verify`, about 1.31M gas of execution (Phase 1). All operations fit comfortably within Robinhood Chain's 32M per-transaction gas limit.

## Estimated cost per operation

The 5× and 10× columns are stress scenarios, not forecasts.

| Operation | Gas | 1× ETH | 1× IDR | 5× IDR | 10× IDR |
|---|---|---|---|---|---|
| Factory deploy (one-time) | 7,983,339 | 0.000160 | 4,163 | 20,816 | 41,631 |
| createVault, new key | 13,653,151 | 0.000274 | 7,120 | 35,599 | 71,198 |
| createVault, existing key | 2,598,716 | 0.000052 | 1,355 | 6,776 | 13,552 |
| depositETH | 27,971 | 0.00000056 | 15 | 73 | 146 |
| approve + depositToken | 106,402 | 0.0000021 | 55 | 277 | 555 |
| withdraw ETH | 1,441,656 | 0.000029 | 752 | 3,759 | 7,518 |
| withdraw token | 1,427,178 | 0.000029 | 744 | 3,721 | 7,442 |

**Initial deployment for Phase 7, estimated:**
- Keccak helper: 4,716,316 gas (Phase 1 measurement, `research/benchmarks/onchain-latest.json`).
- Factory: 7,983,339 gas.
- Total: 12,699,655 gas, about IDR 6,620 at 1×, or about IDR 66,200 at 10×.

A developer test cycle adds one createVault and a few withdrawals, which comes to well under IDR 15,000 at 1×. This is within the IDR 300,000 budget, but bridging or acquiring ETH on Robinhood Chain has its own cost (see `docs/DEPLOYMENT_PREPARATION.md`).

## L1 data-fee caveat
Robinhood Chain is an Arbitrum Nitro chain. A transaction's gas there normally includes an L1 data component, expressed in L2 gas. `NodeInterface.gasEstimateComponents` reported `gasEstimateForL1 = 0` for these calls. So either the chain currently charges no L1 component for them, or the component is not reported under state overrides. **The L1 data cost is therefore unverified.** A withdrawal carries about 2.8 KB of calldata and createVault about 3.9 KB, so these are the operations most exposed if L1 pricing applies. The 5× and 10× columns are the margin for this uncertainty. Re-measure before Phase 7.

## Reproduce
```bash
pnpm --filter @qyron/crypto bench:vault     # local + read-only mainnet, writes research/benchmarks/vault-latest.json
cd contracts && forge test --match-contract Gas -vv
pnpm test:e2e                               # writes research/e2e/lifecycle-receipts.json
```

## Addendum: revalidation 2026-12-09 (read-only, nothing broadcast)

Conditions:
- Block 133,349,600.
- `eth_gasPrice` 20,000,000 wei; latest base fee 20,024,000 wei.
- `eth_chainId` 4663.
- Block `gasLimit` reports Arbitrum's 2^50 placeholder. The binding limit is still the 32M per-transaction cap.

| Operation | `eth_estimateGas` | NodeInterface L1 component |
|---|---|---|
| createVault, new key | 13,661,187 | 8,879 |
| depositETH | 28,316 | n/a |
| withdraw ETH | 1,447,613 | 6,206 |

- These agree, within about 2%, with the session-3 figures above.
- The L1 component is nonzero, which confirms that a zero reading must not be read as "no L1 fee".
- Local Anvil measurements: withdraw 1,415,479 first / 1,399,929 subsequent.

## Phase 7 deployment preflight (read-only, 2026-12-09, block 133,366,722)

Gas price 0.020 gwei. Mainnet `eth_estimateGas` (L1 component from NodeInterface `gasEstimateL1Component`):

| Tx | Gas | L1 part | Gas limit (×1.25) | Fee at 0.02 gwei | Max at 0.1 gwei |
|---|---:|---:|---:|---:|---:|
| Helper | 4,781,111 | 25,956 | 5,976,389 | IDR 2,518 | IDR 15,736 |
| Factory (+ verifier + registry) | 8,148,601 | 98,271 | 10,185,752 | IDR 4,291 | IDR 26,819 |

Required on hand for deployment plus the E2E cycle, with 25% contingency and the 0.001 ETH principal: IDR 147,754 (0.00561 ETH) at IDR 26,329,858/ETH. These are estimates, not spend.
