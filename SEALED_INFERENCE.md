# Sealed inference

An agent owner can send a prompt to an AI model that runs inside a hardware-protected enclave. The prompt and answer are encrypted between the owner's browser and that enclave, and the browser checks the evidence itself.

The model is `locksley-27b`, served by [OffRouter](https://offrouter.org), a third party. QYRON does not run the model or the enclave.

> **Experimental. Unaudited. Not independently reviewed.** Available since 2026-12-30. Tested with only a few real calls, all short.

## The four checks

Each check has its own result. The whole call counts as `VERIFIED` only when all four pass.

| Check | What it means |
|---|---|
| Encryption | The answer opened with a key that only this browser and the enclave could derive |
| CPU attestation | Intel-signed evidence of the machine and software that hold the enclave key |
| GPU attestation | NVIDIA-signed evidence that the GPUs run in confidential mode |
| Receipt | The attested enclave key signed the exact request sent and the exact answer received |

Anything missing, old or inconsistent is reported as `UNVERIFIABLE`, never as verified. If a check before sending fails, nothing is sent. There is no fallback to an unencrypted call or another provider.

## How a call works

1. The owner opens the "Sealed inference" tab of an agent that uses their own OffRouter key, and approves one paid call.
2. The browser checks the enclave with a new random challenge.
3. The browser encrypts the prompt to the attested key: X-Wing (ML-KEM-768 + X25519), HKDF-SHA256 and AES-256-GCM.
4. QYRON's gateway forwards the encrypted bytes once. It never retries.
5. The browser opens the answer and checks the receipt. The answer is shown on the page only and is not saved.

OffRouter charges the owner's own prepaid balance. The agent's budget and per-request maximum apply. The answer cannot call a tool, sign or move funds.

## Who can see what

| Party | Sees |
|---|---|
| Owner's browser | Everything |
| QYRON gateway | Ciphertext, model, sizes, timing and cost. It also stores the owner's OffRouter key, encrypted, to pay for calls. Not the prompt or answer |
| OffRouter gateway | Ciphertext, model, settings, sizes, token counts and the paying account. Not the prompt or answer |
| Enclave | The prompt and answer, in order to run the model |

## Check it yourself

- Receipt of QYRON's first sealed call: <https://offrouter.org/v1/private/receipts/own_chatcmpl-a118ecee76639e3e>
- Live enclave report: <https://offrouter.org/v1/private/attestation?model=locksley-27b>

On 2026-12-31 both showed the same `signing_address`, `0xF4051e5e3772E9cc49677050763885E393Ce663C`. The address changes when OffRouter redeploys the enclave. Matching addresses alone are not the full check: the browser also verifies the Intel and NVIDIA evidence and the receipt signature.

## Limits

- **Trust remains.** You rely on Intel, NVIDIA, the key service of the enclave platform and OffRouter's enclave software.
- **NVIDIA's verdict passes through QYRON's gateway,** because NVIDIA refuses these requests from browsers. NVIDIA signs it for the browser's own challenge, so a changed verdict is refused.
- **Receipts are not post-quantum.** They use an Ethereum ECDSA signature. The Intel and NVIDIA evidence also uses classical signatures. Only the key exchange includes a post-quantum algorithm.
- **A receipt does not sign the model name, time or call ID separately.** The model name is part of the encrypted request whose hash is signed.
- **No forward secrecy.** The enclave key is not new for each call. Whoever obtained it later could open recorded traffic.
- **The website is part of the trust.** A compromised QYRON website could show false results.
- **A redeployment by OffRouter stops the feature** until QYRON has reviewed the new software.
- **Only this tab is sealed.** Ordinary agent runs are not, including runs that use the same model.
- Long and streamed answers are untested.
