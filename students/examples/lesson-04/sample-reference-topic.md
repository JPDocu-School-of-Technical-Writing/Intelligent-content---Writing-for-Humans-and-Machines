---
type: reference
subject: passkeys
audience: end-user
product: securepath-4.2
---

# Passkey Error Codes Reference

## Summary

This reference lists the error codes SecurePath returns during passkey enrollment and sign-in, with the cause and resolution for each.

## Error codes

| Code | When it appears | Resolution |
|---|---|---|
| `PASSKEY_LIMIT_REACHED` | Enrollment — you already have 5 passkeys registered | Delete an existing passkey: **Settings** > **Security** > **Passkeys**, select the passkey, select **Delete** |
| `PASSKEY_DEVICE_UNSUPPORTED` | Enrollment — your device does not meet the minimum OS version | Update your device OS to iOS 16+, Android 9+, macOS 13+, or Windows 10 21H2+ |
| `PASSKEY_DOMAIN_MISMATCH` | Sign-in — the passkey was registered on a different domain | Re-enroll the passkey on the correct SecurePath domain |
| `PASSKEY_SIGN_IN_LOCKED` | Sign-in — passkey sign-in failed three times in a row | Sign in with your account password, then go to **Settings** > **Security** > **Passkeys** and select **Unlock passkey sign-in** |
| `PASSKEY_SYNC_PENDING` | Sign-in — passkey enrolled on another Apple device has not synced yet | Wait a few minutes for iCloud Keychain to sync, then try again |

---

*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
