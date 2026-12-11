# What Is a Passkey?

## Summary

A passkey is a cryptographic credential stored on your device that lets you log in to SecurePath without a password.

## Overview

SecurePath version 4.2 introduces passkey support as an alternative to account password authentication. A passkey uses the WebAuthn Level 2 standard. When you enroll a passkey, SecurePath creates a public-private key pair. The private key stays on your device. The public key is stored on the SecurePath server. When you log in, your device signs a challenge with the private key. The server verifies the signature using the public key. Your password is never transmitted.

Passkeys work with device biometrics (fingerprint or face recognition) or a device PIN. If your device supports biometrics, those are used by default.

**Supported platforms:**

- iOS 16 or later
- Android 9 or later
- Windows 10 version 1903 or later (with Windows Hello enabled)
- macOS Ventura (13.0) or later

SecurePath allows up to five registered passkeys per account. On Apple devices, passkeys sync automatically through iCloud Keychain if iCloud Keychain is enabled.

## Example

A user on an iPhone running iOS 17 opens SecurePath. Instead of typing an account password, they are prompted to authenticate with Face ID. The passkey silently signs the challenge. The user is logged in within two seconds — no password required.
