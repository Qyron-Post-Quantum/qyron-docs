# Key Backup and Recovery Guide

The file format is specified in `KEY_BACKUP_FORMAT.md`. This guide is for users.

## What a vault needs to withdraw
1. Your **wallet** (the ECDSA owner key). Back it up the way your wallet instructs.
2. Your **post-quantum key**. It exists in two forms:
   - the encrypted backup file;
   - the password that unlocks it.

You need **all three**: the wallet, the file and the password. There is no other way to withdraw: no support desk, admin key, reset or recovery contract. This is deliberate. Any recovery path could be used by an attacker, too.

## The backup file
- JSON, under 4 KB, named `qyron-key-<fingerprint>.json`.
- Contents:
  - the key fingerprint (public);
  - the Argon2id parameters and salt;
  - the AES-256-GCM IV;
  - the ciphertext of the 32-byte seed.
- Every header field is authenticated, so any change makes decryption fail.
- QYRON never uploads it. The app downloads it to your device and keeps nothing.

## Good practice
- Keep at least two copies on separate offline media, for example two USB drives in different places.
- Use a long passphrase. Write it down separately from the file, or keep it in a password manager you trust.
- Test every new copy with **Key & backup → Unlock key**.
- **Download new backup** re-encrypts the same key under a new password. Old copies still open with their old passwords. Destroy them if the old password may be exposed.
- Never type the password or load the file on a device you do not trust.

## Restoring
1. Open the app and connect the owner wallet.
2. Select the vault.
3. Go to **Key & backup**, then select the file and enter the password.
4. The app checks that the restored key's fingerprint matches the key registered to this vault. A file for another vault is refused.

## If something is lost

| Lost | Result |
|---|---|
| File **or** password | The ML-DSA key cannot be recovered, and the vault's funds are permanently locked |
| Wallet key | The ECDSA half cannot be produced, and the funds are permanently locked |
| File and password stolen, wallet safe | The thief cannot withdraw. Move funds to a new vault (with a new key) promptly |
| Wallet stolen, file or password safe | The thief cannot withdraw. Move funds promptly |
