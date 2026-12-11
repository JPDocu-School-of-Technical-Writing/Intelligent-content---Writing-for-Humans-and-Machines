# Lesson 6 — Exercise: Write Three Atomic Q&A Pairs

**Lesson:** 6 — Authoring the Q&A Topic
**Deliverable:** Three standards-compliant Q&A topic files in your GitHub repository

You will write three atomic Q&A topic files using the RCTC prompt framework and validate each one with the LAST check and the atomicity test. You will file all three in the `docs/qa/` folder of your documentation repository.

> **Before you start:** You cannot do this exercise if you have not completed Exercise 4 and set up the `docs/qa/` folder in your documentation repository. (Setting Up the Project.)

---

## Background

A Q&A topic is a single question and a self-contained answer. The answer must be complete enough for a reader to act on it without reading any surrounding context. That property — called atomicity — is what makes Q&A topics reliable in AI retrieval systems.

This exercise gives you three questions to answer as Q&A topics using RCTC and LAST.

---

## Q&A topic template

```markdown
---
type: qa
subject: passkeys
---

# [Question — written exactly as a user would ask it]

[One to three sentences. The answer must be self-contained: a reader who sees only this paragraph, with no title or surrounding context, must be able to understand and act on it.]
```

---

## Fact set for this exercise

Use only these facts. Do not add information that is not stated here.

| Fact | Detail |
|---|---|
| Maximum passkeys per account | Five |
| Error when limit is exceeded | PASSKEY_LIMIT_REACHED |
| Fix for PASSKEY_LIMIT_REACHED | Delete an existing passkey: Settings → Security → Passkeys → select passkey → Delete |
| Sign-in fails three times | Account falls back to account password authentication |
| Passkey sign-in — internet required? | No. Sign-in is offline. Only initial enrollment requires a network connection. |
| Apple device sync | Passkeys sync via iCloud Keychain if iCloud Keychain is enabled |
| Android passkey sync | No cross-device sync on Android. Each Android device stores its own passkey. |

---

## The three questions

### Q&A topic 1

**Question:** What happens if passkey sign-in fails three times in a row?

Write an RCTC prompt. Include the relevant fact in the Context element. The Constraints element must state: "The answer must be self-contained — no cross-references to other topics. One to three sentences only."

Apply LAST. File as: `docs/qa/passkey-sign-in-fails.md`

---

### Q&A topic 2

**Question:** How many passkeys can I register in SecurePath?

Write an RCTC prompt. Include the maximum and the error code in the Context element.

Apply LAST. File as: `docs/qa/passkey-limit.md`

---

### Q&A topic 3

**Question:** Do passkeys sync between my Android devices?

Write an RCTC prompt. Include both the Apple iCloud Keychain fact and the Android no-sync fact in the Context — the contrast is the answer.

Apply LAST. File as: `docs/qa/passkey-android-sync.md`

---

## Self-check test

For each Q&A topic you write, apply the atomicity test:

> Copy only the answer paragraph — no title, no frontmatter. Read it aloud. Can someone who has never read anything else about SecurePath passkeys understand and act on this answer?

If the answer is no, one of the following is true:
- The answer refers to another topic or document
- The answer uses a term that needs to be defined in context
- The answer says "see X for more information"

Fix any of these before filing the topic.

---

## Questions or comments?

Post in the course Q&A forum. The instructor reviews and responds there.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
