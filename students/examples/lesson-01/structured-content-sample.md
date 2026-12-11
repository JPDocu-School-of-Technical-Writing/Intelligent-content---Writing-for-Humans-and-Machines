Concept: What Is a Passkey?

Summary: A passkey is a phishing-resistant credential that uses your device's biometric sensors or PIN to verify your identity, replacing the account password as the second authentication factor in SecurePath.

Overview: A passkey stores a private cryptographic key on your device. That key never leaves the device. When you log in, your device performs a verification using the key. Because the key is bound to the exact SecurePath domain, a phishing site on a different domain cannot use it.

SecurePath supports platform authenticators — Touch ID, Face ID, Windows Hello, and Android biometrics — and roaming authenticators such as YubiKey.

---

Task: How to Enroll a Passkey

Summary: This procedure explains how to add a passkey to your SecurePath account.

Prerequisites:
- SecurePath account with account password set
- Device running: macOS 13 or later, iOS 16 or later, Windows 10 21H2 or later, or Android 9 or later

Steps:
1. Sign in to SecurePath with your account password.
2. Navigate to Settings, then Security, then Two-Factor Authentication.
3. Click Add Passkey.
4. Follow your device's biometric prompt.
   Result: Your device shows a passkey confirmation screen.
5. Enter your account password when prompted.
   Result: The passkey is activated. Your device appears in your passkey list.

Result: Your device passkey is active. Future logins use biometric verification.
