# Lesson 5 — Exercise: Draft with RCTC, Validate with LAST

**Lesson:** 5 — Authoring Task and Concept Topics
**Deliverable:** Two standards-compliant topic files in your GitHub repository

You will use Claude.ai and the RCTC prompt framework to draft a Task topic and a Concept topic, then apply the LAST quality check to each one before filing it in your documentation repository. You will need a Claude.ai free account and the GitHub repository you created in Exercise 4.

> **Before you start:** You cannot do this exercise if you have not completed Exercise 4 and created your documentation repository. (Setting Up the Project.)

---

## Background

Earlier in this course you wrote topics manually. This exercise uses the two-pass workflow from the demo: draft with RCTC, validate with LAST. You will produce one Task topic and one Concept topic for the SecurePath documentation system.

**Tools needed:** Claude.ai (free account) and your GitHub repository from the previous exercise.

---

## Additional facts for this exercise

You may also use the facts from the previous exercise. These are new:

**Sign-in flow:**
- After passkey enrollment, the SecurePath login screen shows a "Sign in with passkey" option
- Tapping the option triggers the device's biometric or PIN prompt
- If biometric authentication succeeds, the user is logged in
- If the device has no enrolled biometric, the device PIN is used instead
- Passkey sign-in works offline (the challenge-response happens on-device)
- If sign-in fails three times, the account falls back to account password authentication

**How passkey authentication works:**
- Uses asymmetric cryptography: a public-private key pair
- Private key stored only on the user's device; never leaves the device
- Public key stored on the SecurePath server
- At sign-in, the server sends a one-time challenge; the device signs it with the private key; the server verifies the signature with the public key
- The user's password is never transmitted or stored in readable form
- The WebAuthn Level 2 standard governs the protocol

---

## Part 1 — Task topic: "How to Sign In with a Passkey"

### Step 1 — Write the RCTC prompt

Open Claude.ai. Write a prompt using all four RCTC elements:

| Element | What to write |
|---|---|
| **Role** | A technical writer specializing in authentication features for consumer software |
| **Context** | SecurePath v4.2, passkey sign-in feature, end-user audience, Task topic template (Summary, Prerequisites, Steps with inline Results, Result) |
| **Task** | Write a Task topic titled "How to Sign In with a Passkey" |
| **Constraints** | No background explanation in Steps; one action per step; no sections outside the template; no error handling inside steps; use only the facts provided |

Include the template structure in your Context element so the AI knows exactly what to produce.

### Step 2 — Review the output with LAST

Work through all four checks before accepting any part of the output:

**L — Labels.** Do all headings match the template exactly? (`Summary`, `Prerequisites`, `Steps`, `Result`)

**A — Active voice.** Is every step an imperative verb phrase? ("Tap Sign In", not "The sign-in screen is shown")

**S — Steps.** Does each step contain exactly one action? Split any step that uses "and" to join two actions. Remove any step that is an observation rather than an action.

**T — Terminology.** Replace any incorrect product or feature names. The product is SecurePath. The feature is passkey sign-in.

### Step 3 — Save the corrected topic

Create a new file in GitHub: `docs/tasks/how-to-sign-in-with-a-passkey.md`

Paste the corrected topic. Commit with the message: `Add Task topic: How to Sign In with a Passkey`

---

## Part 2 — Concept topic: "How Passkey Authentication Works"

Concept topics have a parallel RCTC structure — same framework, different template.

**Concept topic template:**
```
# [Title]

## Summary
[One sentence: what this concept is]

## Overview
[2–4 paragraphs explaining the concept, mechanism, or principle]

## Example
[One concrete scenario illustrating the concept]
```

### Step 4 — Write the RCTC prompt

Write a new RCTC prompt for the Concept topic:

| Element | What to write |
|---|---|
| **Role** | A technical writer explaining authentication technology to non-technical users |
| **Context** | SecurePath v4.2, passkey authentication mechanism, end-user audience, Concept topic template (Summary, Overview, Example) |
| **Task** | Write a Concept topic titled "How Passkey Authentication Works" |
| **Constraints** | No procedural instructions in the Overview; no steps; no sections outside the template; use only the facts provided |

### Step 5 — Apply LAST to the Concept output

**L — Labels.** Headings must be exactly: `Summary`, `Overview`, `Example`.

**A — Active voice.** Check all sentences in the Overview. Remove passive constructions where the subject is "the user" or "the system" and the action is hidden.

**S — Steps.** A Concept topic must contain no numbered steps. If the AI added steps, move them to the Task topic or remove them.

**T — Terminology.** Same checks as Part 1.

### Step 6 — Save the corrected topic

Create a new file: `docs/concepts/how-passkey-authentication-works.md`

Commit with the message: `Add Concept topic: How Passkey Authentication Works`

---

## Self-check

1. Open both files in GitHub and read the headings only. Do all headings match the templates?
2. Read your Task topic Steps aloud. Can you hear any step that is not a single imperative action?
3. Search both files for "app" and "application". Did you find any?

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
