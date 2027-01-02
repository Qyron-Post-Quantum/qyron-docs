# Integration guide

QYRON does not yet ship a public SDK. Its hosted MCP endpoint works only for agents that an owner has connected at https://qyronpq.xyz/agents. This guide shows what you can do today with standard Ethereum tooling (Foundry `cast`, viem, ethers) and the open-source repositories.

- Network: Robinhood Chain mainnet, chain ID **4663**
- Public RPC: `https://rpc.mainnet.chain.robinhood.com`
- Explorer: https://robinhoodchain.blockscout.com
- ABIs: [`qyron-contracts/abi/`](https://github.com/Qyron-Post-Quantum/qyron-contracts/tree/main/abi)
- Addresses and code hashes: [`qyron-contracts/deployments/4663.json`](https://github.com/Qyron-Post-Quantum/qyron-contracts/blob/main/deployments/4663.json)

```sh
export RPC=https://rpc.mainnet.chain.robinhood.com
export FACTORY=0x687bcE08D66BF18Ad3D5C288995e4DA1df9b1FF1
```

## 1. Verify what you are talking to

```sh
cast code $FACTORY --rpc-url $RPC | cast keccak
# 0x15639b470103cab3c6416a16ac88d75a81eac58d7effe2574d84ea231771dd0b
cast call $FACTORY "isTreasury(address)(bool)" <treasury> --rpc-url $RPC
```

Only trust a Treasury for which `isTreasury` returns `true` on the pinned factory.

## 2. Read Treasury state

```sh
cast call <treasury> "owner()(address)"                  --rpc-url $RPC
cast call <treasury> "frozen()(bool)"                    --rpc-url $RPC
cast call <treasury> "balanceOf(address)(uint256)" 0x0000000000000000000000000000000000000000 --rpc-url $RPC
cast call <treasury> "allowanceCount()(uint256)"         --rpc-url $RPC
cast call <treasury> "spendable(uint256)(uint256)" 0     --rpc-url $RPC   # what the agent can spend now
cast call $FACTORY  "treasuriesOf(address)(address[])" <owner> --rpc-url $RPC
```

`getAllowance(uint256)` returns the full allowance struct (agent, caps, expiry, recipients, spend counters).

## 3. Spend as an agent

An agent is an ordinary EOA named in a dual-signed allowance. It spends directly:

```sh
cast send <treasury> "agentSpend(uint256,address,uint256)" <allowanceId> <recipient> <amountWei> \
  --rpc-url $RPC --account <agent-keystore>
```

Before sending, check `spendable(allowanceId)` and that the recipient is on the allowance list. Spends outside the bounds revert. They never partially succeed.

Keep the agent key in a keystore or signer service, never in source code or prompts. The agent key can spend only what the allowance permits, so size allowances for the case where the agent key leaks.

## 4. Owner operations

Creating Treasuries and owner operations need an ML-DSA-44 key and dual signatures:
- `createTreasury` needs a proof of possession.
- `withdraw`, `setAllowance`, `setGuardian` and `unfreeze` need both signatures.

The supported path is the QYRON web application at https://qyronpq.xyz, which keeps keys on your device. To build your own owner tooling, use [`qyron-crypto`](https://github.com/Qyron-Post-Quantum/qyron-crypto) for key generation and message encoding, and the contract's `authDigest` / `authPqMessage` views to cross-check the encoding. Treat that as advanced use: a mistake can lock funds.

Single-signature owner actions are ordinary transactions from the owner address: `depositETH()` (payable), `freeze()` and `revokeAllowance(uint256)`.

## 5. Check an agent's post-quantum credential

One free, read-only call answers yes, no or unknown for any ERC-8004 agent:

```sh
curl -s https://api.qyronpq.xyz/public/passport/check \
  -H 'content-type: application/json' -d '{"agent": 28777}'
```

Never treat `unknown` as `no`. The answer is not a trust score and does not approve a payment. Fields, limits and a way to check without QYRON's servers: [AGENT_PASSPORT.md](AGENT_PASSPORT.md).

Before paying an agent, one more free call checks the address and the amount you were given. It answers `match`, `stop` or `unknown`, and only `match` is a match:

```sh
curl -s -X POST https://api.qyronpq.xyz/public/passport/pay-check \
  -H 'content-type: application/json' \
  -d '{"agent": "28725", "pay_to": "0x000000000000000000000000000000000000dEaD", "amount_usd": "0.50"}'
```

Agents that pay through Raeto can buy the first check for $0.01 a call at `/public/raeto/passport-check` (HTTP 402 with the price when unpaid).

## 6. Not available publicly

The QYRON gateway (Guard, Sentinel, Radar, MCP agent interface, paper trading, swap proposals) is a hosted, experimental service. Its source is not published. Apart from the passport checks above, its APIs are not documented. All of it may change without notice.
