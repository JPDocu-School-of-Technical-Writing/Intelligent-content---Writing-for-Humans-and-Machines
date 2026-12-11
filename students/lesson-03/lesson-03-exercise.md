# Lesson 3 — Exercise: Label the Anatomy

**Lesson:** 3 — The Four Information Types
**Deliverable:** Annotated topic with violations identified and one fix proposed, saved as `lesson-03-answers.md` in your forked course repository

You will annotate a flawed Task topic, identify at least two structural violations, and propose one specific fix. You will save your answers in your forked course repository.

> **Before you start:** You cannot do this exercise if you have not forked the course repository. (Covered in Exercise 1 — The Problem and the Solution.)

---

## Background

You have seen a correct Task topic in the demo. Now you are going to annotate a flawed one.

The topic below is a draft Task topic for the SecurePath passkeys feature. It has structural violations — places where the template rules are broken.

Your job is to:
1. Mark the required elements that are present (Summary, Prerequisites, Steps, Result).
2. Identify the structural violations.
3. Propose one specific fix for one violation.

---

## The document

---

**How to Enroll a Passkey in SecurePath**

Passkeys are a modern authentication method that replaces your account password with biometric verification. SecurePath added passkey support in version 4.2 as part of the platform's ongoing security improvements. The underlying technology is called WebAuthn, which is a standard defined by the World Wide Web Consortium.

Steps:

1. Open SecurePath and navigate to Settings.

2. Click on the Security section. This is where you manage all authentication methods for your account, including passkeys, TOTP, and backup codes.

3. Find Two-Factor Authentication and click Add Passkey and follow your device's fingerprint or face recognition prompt.

4. Your device will verify your identity. If the verification is successful, the passkey is created and stored on your device.

5. Optionally, name your passkey (for example, "Work MacBook") to make it easier to manage later.

**What Happens After You Enroll**

Once you have enrolled a passkey, you can use it to log in without entering your account password. Your passkey is specific to the device you enrolled it on. If you have an Apple device and iCloud Keychain enabled, the passkey will sync automatically to your other Apple devices.

---

## Questions

Answer these questions in your notes. Be specific: quote the sentence or section you are referring to.

**Question 1 — Required elements**

Which required sections of a Task topic are missing from this document?

**Question 2 — Violations**

Identify at least two structural violations. For each violation, name the rule it breaks.

(Hint: think about information types, step structure, and what belongs in a Task topic vs. a Concept topic.)

**Question 3 — Your fix**

Choose one violation and write the corrected version. For example: if a step contains two actions, split it into two correctly formatted steps.

---

## Save your answers

> **Reminder:** Press `.` (period) on your repository page to open **github.dev** — VS Code in your browser. See Exercise 1 for a full walkthrough.

1. Go to your forked repository on GitHub and press `.` (period) to open github.dev.
2. In the **Explorer** panel, navigate to `students/lesson-03/`.
3. Right-click the folder and select **New File**. Name it `lesson-03-answers.md` and press Enter.
4. Write your answers to all three questions. For each violation you identify, quote the specific sentence or section and name the rule it breaks.
5. Open the **Source Control** panel (`Ctrl+Shift+G` or `Cmd+Shift+G`). Stage your file, type the commit message `Lesson 3 answers`, and click **Commit & Push**.

---

## Questions or comments?

Post in the course Q&A forum. The instructor reviews and responds there.

---

## Reference template

**Task topic structure:**

```
# How to [verb] [object]
## Summary
[One sentence: what this procedure achieves.]
## Prerequisites
- [Item 1]
- [Item 2]
## Steps
1. [One action — imperative mood.]
   Result: [What changes after this step, if visible.]
2. [Next action.]
## Result
[What the reader has when all steps are complete.]
```

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
