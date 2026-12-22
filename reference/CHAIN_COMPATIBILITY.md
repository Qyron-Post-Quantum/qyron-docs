# Robinhood Chain Compatibility

All observations below were taken on **2026-12-08 (15:08–15:25 UTC)**. "Observed" means an actual RPC response; "Documented" means quoted from official docs. Nothing was broadcast: every on-chain check used read-only `eth_call` / `eth_estimateGas`.

## Sources

| Source | URL | Retrieved |
|---|---|---|
| Official docs: About | https://docs.robinhood.com/chain | 2026-12-08 |
| Official docs: Connecting | https://docs.robinhood.com/chain/connecting | 2026-12-08 |
| Official docs: Differences from Ethereum | https://docs.robinhood.com/chain/differences-from-ethereum | 2026-12-08 |
| Official docs: Gas & fees | https://docs.robinhood.com/chain/gas-and-fees | 2026-12-08 |
| Official docs: Deploy smart contracts | https://docs.robinhood.com/chain/deploy-smart-contracts | 2026-12-08 |
| Official docs: Protocol contracts | https://docs.robinhood.com/chain/protocol-contracts | 2026-12-08 |
| Official docs: Run a full node | https://docs.robinhood.com/chain/run-a-full-node | 2026-12-08 |
| Public RPC (official) | https://rpc.mainnet.chain.robinhood.com | 2026-12-08 |

## Verified configuration

| Parameter | Value | How verified |
|---|---|---|
| Chain ID | **4663** (`0x1237`) | Documented; observed `eth_chainId` = `0x1237`, `net_version` = `4663` |
| Native gas token | ETH | Documented |
| Stack | Arbitrum Nitro L2 on Ethereum, blobs for DA, BoLD validators (permissioned) | Documented; `web3_clientVersion` = `nitro/v3.13.0-rc.9+b72783f-20261116T155937Z/linux-arm64/go1.27.3` |
| ArbOS version | **61** | Documented "runs ArbOS 61"; observed `ArbSys.arbOSVersion()` = 116 (Nitro reports 55 + ArbOS version) |
| Public RPC | `https://rpc.mainnet.chain.robinhood.com` | Documented as rate-limited and "not recommended for production use"; responsive |
| Explorer | `https://robinhoodchain.blockscout.com` (Blockscout) | Documented |
| Contract verification | `forge verify-contract <addr> <path>:<Name> --chain-id 4663 --rpc-url $RH_RPC_URL --verifier blockscout --verifier-url https://robinhoodchain.blockscout.com/api/` | Documented |
| Deployment | `forge create`/`forge script` against `RH_RPC_URL` | Documented |
| Max code size / initcode | 96 KB / 192 KB | Documented only. QYRON's largest artifact is 24,032 B, so it never depends on the larger limit |
| Per-tx gas limit | **32,000,000** | Observed `ArbGasInfo.getGasAccountingParams()` = (speedLimit 7,000,000/s, poolMax 32,000,000, txGasLimit 32,000,000) |
| Block `gasLimit` header | 1,125,899,906,842,624 (2^50) | Observed. This is an Arbitrum header artifact, not a usable limit; the 32M per-tx limit governs |
| L2 base fee | 0.02028 gwei (block 133,158,885), 0.02022 gwei later | Observed `baseFeePerGas`, `eth_gasPrice` = 20,246,000 wei |
| Priority fee | 0 | Observed `eth_maxPriorityFeePerGas`; docs: ordering is first-come first-served |
| Fee model | L2 execution gas + L1 data fee, both folded into the gas charged | Documented; observed NodeInterface split (below) |

### Opcode and precompile probes (observed, live mainnet, `eth_call` with init code)

| Probe | Result |
|---|---|
| PUSH0 (Shanghai) | executes |
| MCOPY, TSTORE, BLOBHASH (Cancun) | execute |
| CLZ `0x1e` (Osaka) | executes |
| INVALID `0xfe` (control) | `invalid opcode: INVALID`, so the probe method distinguishes |
| ArbWasm `stylusVersion()` | 3 (`inkPrice` 10000, `maxStackDepth` 22000). Stylus is active but not documented for this chain |
| P256VERIFY at `0x100` | no code reported by `cast` (a precompile has no code, so this is inconclusive). Not used by QYRON |

Solidity is built with `evm_version = "osaka"`, the target the vendored verifier was developed and measured against. The probes above show the chain executes the Cancun and Osaka opcodes that this target can emit.

### End-to-end execution on the real chain (strongest check)

`packages/crypto/scripts/bench-onchain.ts` deploys the helper, verifier and key blob on a local Anvil node, copies the exact deployed runtime bytecode, and asks the **real Robinhood Chain mainnet node** to execute `verify()` through `eth_call` with state overrides at block 133,166,761:

| Check | Result |
|---|---|
| Valid engine-produced ML-DSA-44 signature | **accepted (`true`)** |
| Same signature, 1-bit modified message | **rejected (`false`)** |
| `eth_estimateGas` (full tx, includes L1 component) | **1,396,644 gas** |
| NodeInterface `gasEstimateForL1` (same calldata) | 16,637 gas units at `l1BaseFeeEstimate` 6,645,074 wei |

So the verifier runs on ArbOS 61 itself, not only on a local EVM.

## Discrepancies and caveats

1. **Node version.** The docs' node image is `offchainlabs/nitro-node:v3.11.2-3599aca`, while the public RPC reports `nitro/v3.13.0-rc.9`. The ArbOS version (61) agrees. Treat the docs image as a minimum.
2. **L1 base fee.** `ArbGasInfo.getL1BaseFeeEstimate()` and `getPricesInWei().perL1CalldataByte` returned **0**, while `NodeInterface.gasEstimateComponents` returned `l1BaseFeeEstimate = 6,645,074` and a non-zero L1 gas component. Use `eth_estimateGas` (which accounts for both, as the docs say) for budgeting, not ArbGasInfo alone.
3. **NodeInterface `gasEstimate` with state overrides** returned 126,059. That is not meaningful: the virtual NodeInterface call does not see the overridden code. Only its L1 component is used here.
4. **Explorer.** A third-party guide (Chainstack) names `robinscan.io`. The official docs name Blockscout, so QYRON uses Blockscout only.
5. **`block.number`** returns an L1 block estimate and **`prevrandao`** is constant (documented). QYRON must use `block.timestamp` for deadlines and never use on-chain randomness.
6. **Sequencer screening.** The sequencer excludes transactions from sanctioned addresses (documented). This is an availability consideration for users.
7. **Native PQ support.** No native or precompiled post-quantum verification exists on Robinhood Chain (none documented, none in the precompile list). Verification runs in ordinary EVM bytecode. Stylus (observed active) is a possible future gas optimization, but it is not relied upon until it is documented for this chain.

## Deployment feasibility (Phase 7, not executed)

Every artifact is under the 24,576-byte EIP-170 limit. The most expensive single transaction is the verifier deployment at 5.18M gas (Anvil), well inside the 32M per-tx limit. There are no network-level blockers for the proposed architecture.
