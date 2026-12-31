# QYRON Documentation

**QYRON — The Sealed Layer for AI Agents.** Post-quantum authorization and programmable capital boundaries for autonomous agents on Robinhood Chain (chain ID 4663).

Website: https://qyronpq.xyz

> **Experimental. Unaudited. Not independently reviewed.** Mainnet contracts hold real ETH under small immutable caps. Use only amounts you can afford to lose. QYRON is not "quantum-proof".

## Start here

| Document | What it covers |
|---|---|
| [STATUS.md](STATUS.md) | What is live, experimental, simulated and planned |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System overview: owner, agent, contracts, verifier |
| [TREASURY_PLUS.md](TREASURY_PLUS.md) | Treasury+ in detail: authority model, allowances, lifecycle |
| [AGENT_PASSPORT.md](AGENT_PASSPORT.md) | Post-quantum credentials for ERC-8004 agents: what they show and how to check one |
| [SEALED_INFERENCE.md](SEALED_INFERENCE.md) | Encrypted AI calls to an attested enclave: the four checks, who can see what, and limits |
| [INTEGRATION.md](INTEGRATION.md) | Verifying deployments and reading or using Treasury+ from your own tools |
| [SECURITY_DISCLOSURES.md](SECURITY_DISCLOSURES.md) | Risks, wallet compatibility, Option B, known limitations |
| [ROADMAP.md](ROADMAP.md) | Milestones and what is deliberately not available yet |
| [reference/](reference/) | Technical specifications: authorization encoding, cryptography engine, key backup, threat model, gas |

Source code: [`qyron-contracts`](https://github.com/Qyron-Post-Quantum/qyron-contracts) (Solidity) and [`qyron-crypto`](https://github.com/Qyron-Post-Quantum/qyron-crypto) (TypeScript ML-DSA-44 engine). The web application, gateway and operating infrastructure are not open source.

Release references: production commit `6f291f4`, documentation checkpoint `dca9995` (QYRON's private development repository).

## License

Documentation © 2026 QYRON contributors, licensed under [CC BY 4.0](LICENSE). The QYRON name and logo are not licensed under it.
