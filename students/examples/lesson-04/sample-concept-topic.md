---
type: concept
subject: passkeys
audience: end-user
product: securepath-4.2
---

# What Is a Passkey?

## Summary

A passkey is a phishing-resistant credential that uses your device's biometric sensor or screen lock to verify your identity, replacing the account password as the primary sign-in method in SecurePath.

## Overview

A passkey stores a private cryptographic key on your device. That key never leaves the device. When you sign in, your device uses the key to perform a cryptographic verification with SecurePath. Because the key is bound to the exact SecurePath domain, a fake website on a different domain cannot use it — even if it looks identical.

SecurePath supports platform authenticators (Touch ID, Face ID, Windows Hello, and Android biometrics) and hardware authenticators such as YubiKey.

Passkeys are available on iOS 16 or later, Android 9 or later, macOS 13 or later, and Windows 10 21H2 or later.

## Example

A user on an iPhone opens SecurePath and is prompted to sign in. Instead of typing a password, they tap the Face ID prompt. SecurePath verifies the biometric response against the stored passkey and grants access — no password entered, no phishing risk.

---

*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
