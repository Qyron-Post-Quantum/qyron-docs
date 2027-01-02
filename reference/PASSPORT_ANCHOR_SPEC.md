# Passport Anchor specification

Record format version 1, resolver version 2. Deployed on chain 4663 on 2026-12-29. **Experimental, unaudited, not independently reviewed.** Overview: [../AGENT_PASSPORT.md](../AGENT_PASSPORT.md).

Code: `src/passport/QyronPassportAnchor.sol` in `qyron-contracts`; `src/passport/` in `qyron-crypto`.

## 1. Two parts

- **The anchor contract** stores evidence. `anchorAsOwner` accepts only the agent's current ERC-8004 owner (owner lane). `anchorAsRelay` accepts anyone (relay lane), and the sender gains no trust from it. A record is 1 to 8,192 bytes. The contract does not interpret it.
- **The resolver** runs off-chain. It replays the registry's and the anchor's events and decides the agent's status. It is a pure function without network or clock.

Each lane is a hash chain, so a missing or changed record is detected:

```
head = keccak256(abi.encode(prevHead, chainId, anchor, agentId, ownerLane, index,
                            sender, owner, agentWallet, timestamp, keccak256(record)))
```

## 2. Record

`record = abi.encode(statement, activeSig, newSig)`. Bytes that do not re-encode to exactly the same value are rejected.

The statement is this tuple, in order: `uint8 version`, `uint8 kind`, `uint256 chainId`, `address anchor`, `address identityRegistry`, `uint256 agentId`, `address owner`, `address agentWallet`, `address successor`, `address successorWallet`, `bytes32 prev`, `uint32 lineage`, `uint32 keyVersion`, `uint64 epoch`, `uint64 expiresAt`, `bytes32 target`, `bytes rawPk`.

Both signatures are ML-DSA-44, pure mode, empty context, over the 32-byte hash `keccak256("QYRON-PASSPORT-V1" ‖ abi.encode(statement))`. Other QYRON messages are 192, 256 or 320 bytes long, so a signature cannot be moved between them.

| Kind | Lane | ML-DSA-44 signatures | Effect |
|---|---|---|---|
| 1 `ENROLL` | owner | new key | First credential |
| 2 `RENEW` | owner | active key | Later expiry |
| 3 `UPDATE_WALLET` | owner | active key | Accepts a changed agent wallet |
| 4 `UNFREEZE` | owner | active key | Ends a freeze |
| 5 `ROTATE` | owner | active and new key | Replaces the key |
| 6 `ENDORSE_INTENT` | owner | active key | Names the next owner, wallet and key, for at most 30 days |
| 7 `ENDORSED_TRANSFER` | owner (the new one) | new key | Completes an endorsed transfer |
| 8 `FREEZE` | owner, or relay | none as owner; active key by relay | Stops the credential until unfrozen |
| 9 `REVOKE` | relay | active key | Ends the credential |
| 10 `RESET_REQUEST` | owner | new key | Starts a new lineage after 30 days, for example after key loss |
| 11 `RESET_CANCEL` | relay | active key | Cancels a pending reset |
| 12 `RESET_CONTEST` | relay | active key | Records an objection. Also possible after `REVOKE` |
| 13 `PAYMENT` | owner | active key | Names one address to pay on this chain, for at most 90 days (rule 10) |

A credential is valid for at most 365 days.

**Kind 14, Raeto record seal (2027-01-01, experimental).** A record of kind 14 in the owner lane, signed by the active key, carries in `target` the keccak256 hash of one Raeto account statement file. `successor`, `successorWallet`, `expiresAt`, `rawPk` and `newSig` are empty. The resolver ignores kind 14 and counts it as a rejected record, so a seal never changes a credential, and no other use may take kind 14. A seal counts while the credential is `ACTIVE` and owner, wallet, key version, lineage and epoch are unchanged. Each statement names the hash of the one before it, so a seal covers that statement and all earlier ones. It does not show that Raeto's figures are right.

## 3. State rules

1. Every accepted record moves the binding hash `last`, except `RESET_REQUEST` and `RESET_CONTEST`. Activating a reset sets it to the request's hash.
2. A record must carry the current `last` and `epoch`. `RESET_CANCEL` and `RESET_CONTEST` are bound by the request ID in `target` instead. A resubmitted record therefore fails.
3. A change of owner or agent wallet stops the credential (`OWNER_CHANGED`, `WALLET_CHANGED`) and ends a pending reset. Only an endorsed transfer to the named owner and wallet carries it over.
4. A transfer from an owner to the same owner counts as a change of owner. Setting the same wallet again does not count as a wallet change.
5. `RENEW`, `UPDATE_WALLET`, `ROTATE` and `UNFREEZE` end a pending reset.
6. New keys must pass a check for degenerate keys.
7. A reset credential stays marked as reset, and as contested if the old key objected.
8. Anything missing, inconsistent or over a limit gives `UNVERIFIABLE`, never `ACTIVE`. A failed read is never reported as "not found".
9. The identity registry is upgradeable. The resolver pins its reviewed implementation, and any other implementation gives `UNVERIFIABLE`.
10. `PAYMENT` (resolver version 2): `successor` is the address, `target` is the ID of the previous accepted `PAYMENT` or zero, `successorWallet` is zero and `rawPk` is empty. It is accepted only while the credential is `ACTIVE`, and its expiry is not after the key's own. It counts while the credential is `ACTIVE`, the epoch is unchanged and it has not expired. It does not move `last` or `epoch`, so a version 1 resolver counts it as an invalid record and agrees on everything else.

## 4. Reading the chain

The reader asks two providers for the state and the full logs, then cuts the history at the lowest finalized block. If the providers differ, or a request fails, the result is `UNVERIFIABLE`.

## 5. Live proof

A consumer can send a challenge that the Passport key signs. The challenge is bound to the agent, the credential, an audience, a purpose, a one-time nonce and at most 5 minutes. By default the check refuses credentials that were reset, contested or have a reset pending. It proves that the key holder answered. It says nothing about the program the agent runs.

This is library code in `qyron-crypto`. QYRON does not offer it as a service.

## 6. Known limits

- QYRON's hosted answers come from its gateway. The website checks signatures and history again in the browser, but it trusts the gateway for completeness and for the statement that two providers agree. `pnpm passport:verify` in `qyron-crypto` avoids that.
- Two agreeing providers do not prove that the history is complete.
- Only finalized blocks count, so a new record appears with a delay. While the providers are busy, a hosted answer can be up to 30 minutes old and is marked `stale`.
- Someone with a stolen owner wallet can enroll first, or request a reset and wait 30 days. A stolen Passport key can freeze or revoke. The format cannot prevent either.
- A stolen owner wallet can make a valid credential fail the default live proof by requesting a reset, until that reset is cancelled.
- An address the owner approved on the registry can change the wallet or transfer the agent, which ends a pending reset or endorsement.
- Many relay records can push an agent over the resolver's limits. The result is then `UNVERIFIABLE`: safe, but unavailable.
- An owner contract that transfers the agent inside its own mint callback leaves misleading registry logs. That agent stays `UNVERIFIABLE` until its wallet is set again.
- A past registry upgrade that was later reverted is not detected.
- Key management pages and the Raeto record seal were released on 2027-01-01 without an independent review. Ending a key cannot be undone, and a bug could show a seal that should not count. The reader for seals is not in `qyron-crypto` yet.

## 7. Internal testing

Not an audit. Results of 2026-12-29 in the public repositories:

- The contract tests include Solidity and TypeScript parity, and an opt-in fork test against the real registry and a real Safe owner.
- A second resolver in Python, with its own Keccak, ABI and state code and OpenSSL for signatures, gave the same result on 1,174 generated histories, including `PAYMENT` records (2026-12-30). Both resolvers were written by the same team from the same rules, so they could share a misunderstanding.
- Gas, measured on a local fork, excluding any L1 data fee: deployment 580,794; `ENROLL` 187,599; `ROTATE` 279,190.
