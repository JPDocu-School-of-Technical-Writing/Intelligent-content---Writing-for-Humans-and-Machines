# Lesson 2 — Exercise: Sort the Fragments

**Lesson:** 2 — The Information Model
**Deliverable:** Completed classification table saved as `lesson-02-answers.md` in your forked course repository

You will read ten fragments of raw content about the SecurePath passkeys feature and classify each one into one of the four topic types: Concept, Task, Reference, or Q&A. You will save your completed classification table in your forked course repository.

> **Before you start:** You cannot do this exercise if you have not forked the course repository. (Covered in Exercise 1 — The Problem and the Solution.)

---

## Background

Your information model defines four topic types: Concept, Task, Reference, and Q&A.

Before writing begins, an information architect looks at raw content and asks: what type of information is this? This exercise gives you ten fragments of raw content about the SecurePath passkeys feature. Your task is to classify each one.

---

## The four topic types

**Concept** — answers: *What is this?*

```markdown
# What is [topic name]

## Summary
## Overview
## Example
```
[Full template](../templates/template-concept.md)

---

**Task** — answers: *How do I do this?*

```markdown
# How to [verb] [object]

## Summary
## Prerequisites
## Steps
   1. [Action]
      Result: [What happens]
## Result
```
[Full template](../templates/template-task.md)

---

**Reference** — answers: *What are the values or options?*

```markdown
# [Subject] Reference

## Summary
## [Section heading]
| [Column 1] | [Column 2] |
```
[Full template](../templates/template-reference.md)

---

**Q&A** — answers: *one specific question with one self-contained answer*

```markdown
# [Question — phrased as the user would ask it. One thing only.]

[Answer — complete in isolation. Include every value, step, condition,
or action the reader needs. Do not assume the reader has read anything else.]
```
[Full template](../templates/template-qa.md)

---

**How to distinguish similar types:**

- Explains an idea or principle — no steps, no values list → **Concept**
- Describes numbered steps toward a specific result → **Task**
- Is a table or structured list of values, specs, or parameters → **Reference**
- Is phrased as a question (or could be rephrased as one) with a complete, standalone answer → **Q&A**

---

## Instructions

Read each fragment. Decide which of the four types it belongs to and write your answer in the classification table.

**Note:** Some fragments could fit more than one type. That is intentional — write the type you think is the best fit and note your reasoning in the table.

---

## Fragments

**Fragment 1**
"A passkey stores a private cryptographic key on your device. That key never leaves the device. When you log in, your device performs a cryptographic verification using that key."

**Fragment 2**
"1. Navigate to Settings. 2. Select Security > Two-Factor Authentication. 3. Click Add Passkey. 4. Follow your device's biometric prompt. 5. Enter your account password to confirm."

**Fragment 3**
"Supported platforms: macOS 13 or later, iOS 16 or later, Windows 10 21H2 or later, Android 9 or later."

**Fragment 4**
"Q: Why is my passkey not working on my new iPhone?
A: If you recently purchased a new iPhone, your passkey may not have synced from iCloud Keychain yet. Wait a few minutes and try again. If the problem persists, enroll a new passkey on the new device."

**Fragment 5**
"Phishing-resistant authentication works because the passkey credential is bound to the exact SecurePath domain. A fake website on a different domain cannot use the credential, even if the site looks identical."

**Fragment 6**
"To remove a passkey from your account: sign in to SecurePath, navigate to Settings > Security > Passkeys, select the passkey you want to remove, and click Remove."

**Fragment 7**
"Maximum passkeys per account: 5. Minimum enrollment timeout: not applicable. Maximum enrollment timeout: 60 seconds. Supported interface types: USB-A, USB-C, NFC (hardware keys)."

**Fragment 8**
"Q: Can I use the same passkey on multiple Apple devices?
A: Yes. Passkeys enrolled on Apple devices sync automatically via iCloud Keychain if iCloud Keychain is enabled. After syncing, the passkey appears in your Settings > Passwords on all linked Apple devices."

**Fragment 9**
"SecurePath passkeys use the WebAuthn Level 2 standard, as defined by the World Wide Web Consortium."

**Fragment 10**
"If your enrollment fails with the error PASSKEY_LIMIT_REACHED, you have already enrolled the maximum number of passkeys for your account. Remove an existing passkey before adding a new one."

---

## Classification table

Copy this table and fill in the Type and Reasoning columns. You will save it to your repository in the next step.

| # | Fragment (first words) | Type | Reasoning |
|---|---|---|---|
| 1 | "A passkey stores a private cryptographic key..." | | |
| 2 | "1. Navigate to Settings..." | | |
| 3 | "Supported platforms: macOS 13..." | | |
| 4 | "Q: Why is my passkey not working..." | | |
| 5 | "Phishing-resistant authentication works because..." | | |
| 6 | "To remove a passkey from your account..." | | |
| 7 | "Maximum passkeys per account: 5..." | | |
| 8 | "Q: Can I use the same passkey..." | | |
| 9 | "SecurePath passkeys use the WebAuthn Level 2 standard..." | | |
| 10 | "If your enrollment fails with PASSKEY_LIMIT_REACHED..." | | |

---

## Save your answers

> **Reminder:** Press `.` (period) on your repository page to open **github.dev** — VS Code in your browser. See Exercise 1 for a full walkthrough.

1. Go to your forked repository on GitHub and press `.` (period) to open github.dev.
2. In the **Explorer** panel, navigate to `students/lesson-02/`.
3. Right-click the folder and select **New File**. Name it `lesson-02-answers.md` and press Enter.
4. Paste your completed classification table with both columns filled in.
5. Open the **Source Control** panel (`Ctrl+Shift+G` or `Cmd+Shift+G`). Stage your file, type the commit message `Lesson 2 answers`, and click **Commit & Push**.

---

## Questions or comments?

Post in the course Q&A forum. The instructor reviews and responds there.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
