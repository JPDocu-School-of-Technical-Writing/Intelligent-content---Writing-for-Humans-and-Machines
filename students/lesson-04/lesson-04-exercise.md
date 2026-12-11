# Lesson 4 — Exercise: Write Your First Documentation Set

**Lesson:** 4 — Setting Up the Project
**Deliverable:** A GitHub repository with three structured Markdown files in the `docs/` folder

You will create a new GitHub repository for your documentation project and write three topic files from scratch — a Concept topic, a Task topic, and a Reference topic — using the course templates. No AI tools in this exercise: the goal is to understand the template structure before using AI to draft against it.

> **Before you start:** You cannot do this exercise if you have not completed Exercises 2 and 3. (The Information Model and The Four Information Types.) You need to understand the four topic types before you can create files for each type.

---

## Background

In Lessons 1–3, you worked in your fork of the course repository — reading exercise materials and saving your answers. That repository stays as your exercise record.

This lesson, you create a separate repository for your documentation project. This is the one you will build through Lessons 4–8 and publish as a complete user guide in Lesson 8. The two repositories are separate: one is your course notes, the other is your work product.

The instructor just showed you how to create a GitHub repository with a `docs/` folder structure that mirrors the information model. Now you will build your own documentation set for the SecurePath passkeys feature.

You will write three topics — no AI tools, no drafts from other sources. This is a manual exercise so that you understand the template from the inside.

---

## What you are building

A GitHub repository named `securepath-docs-[your-github-username]` (for example, `securepath-docs-jsmith`) containing:

```
docs/
  concepts/
    what-is-a-passkey.md
  tasks/
    how-to-enroll-a-passkey.md
  reference/
    passkey-compatibility.md
```

---

## Source material

Use only the facts below. Do not add facts that are not listed here — if the template asks for something you do not have a fact for, leave the section header with a placeholder note in brackets.

**SecurePath v4.2 passkeys — fact set**

- SecurePath version 4.2 added passkey support
- A passkey is a cryptographic credential stored on the user's device
- Passkeys use the WebAuthn Level 2 standard
- Passkeys replace the account password for authentication
- Login uses device biometrics (fingerprint, face recognition) or device PIN
- The private key stays on the device; the public key is on the server; the password is never transmitted
- Supported platforms: iOS 16 or later, Android 9 or later, Windows 10 v1903 or later (Windows Hello enabled), macOS Ventura 13.0 or later
- Maximum five passkeys per account
- Apple devices: passkeys sync via iCloud Keychain (requires iCloud Keychain to be enabled)
- To enroll: open SecurePath → Settings → Security → Passkeys → Add passkey → follow device prompts
- After enrollment, biometric or PIN prompt replaces the account password on subsequent logins
- Error PASSKEY_LIMIT_REACHED: appears when you try to add a sixth passkey; fix: delete an existing passkey first

---

## Step 1 — Create the repository

1. Go to [github.com](https://github.com) and log in.
2. Click **New repository**.
3. Name it `securepath-docs-[your-github-username]` — for example, `securepath-docs-jsmith`.
4. Set it to **Public**.
5. Check **Add a README file**.
6. Click **Create repository**.

> **Privacy reminder:** This repository is public — anyone on the internet can read its contents. Use only the fictional SecurePath facts provided in this exercise. Do not store any personal, private, or confidential information in a public repository.

---

## Step 2 — Build the folder structure

> **Opening the editor:** Press `.` (period) on your securepath-docs repository page to open **github.dev** — VS Code in your browser with Markdown preview. No installation required. You will use github.dev to create and edit all Markdown files in this lesson. Press `Ctrl+Shift+V` (Windows/Linux) or `Cmd+Shift+V` (Mac) on a `.md` file to open the rendered preview.

For each of the three folders below, create a placeholder file to initialize the folder.

| Folder path | Placeholder file | Note |
|---|---|---|
| `docs/concepts/` | `.gitkeep` | Concept topics |
| `docs/tasks/` | `.gitkeep` | Task topics |
| `docs/reference/` | `.gitkeep` | Reference topics |
| `docs/qa/` | `.gitkeep` | Q&A topics — stays empty until Lesson 6 |

For each folder: in github.dev, click the **New File** icon in the Explorer panel header, type the full path (e.g. `docs/concepts/.gitkeep`), and press Enter. Commit all four files via the **Source Control** panel (`Ctrl+Shift+G` or `Cmd+Shift+G`).

---

## Step 3 — Write the Concept topic

In the **Explorer** panel, navigate to `docs/concepts/` and create a new file named `what-is-a-passkey.md`.

Use this template:

```markdown
# What Is a Passkey?

## Summary

[One sentence: what a passkey is]

## Overview

[2–4 paragraphs explaining what passkeys are, how they work, what standards they use, and what platforms they support]

## Example

[One concrete scenario showing a user logging in with a passkey]
```

Fill in the template using the fact set above. Each section must contain your own text — do not copy the fact set verbatim.

Commit with the message: `Add Concept topic: What Is a Passkey?`

---

## Step 4 — Write the Task topic

In the **Explorer** panel, navigate to `docs/tasks/` and create a new file named `how-to-enroll-a-passkey.md`.

Use this template:

```markdown
# How to Enroll a Passkey

## Summary

[One sentence: what this procedure accomplishes]

## Prerequisites

- [Requirement 1]
- [Requirement 2]

## Steps

1. [Action]
   Result: [Immediate result of this step, if visible]
2. [Action]
   Result: [Immediate result, if applicable]
3. [Action]
4. [Action]
   Result: [Immediate result]

## Result

[One sentence describing the final state after completing all steps]
```

Fill in the template using the fact set. Each step must be one action, written as an imperative verb phrase.

Commit with the message: `Add Task topic: How to Enroll a Passkey`

---

## Step 5 — Write the Reference topic

In the **Explorer** panel, navigate to `docs/reference/` and create a new file named `passkey-compatibility.md`.

Use this template:

```markdown
# Passkey Compatibility Reference

## Summary

[One sentence: what this table covers]

| Platform | Minimum version | Notes |
|---|---|---|
| [Platform 1] | [Version] | [Note if any] |
| [Platform 2] | [Version] | [Note if any] |
| [Platform 3] | [Version] | [Note if any] |
| [Platform 4] | [Version] | [Note if any] |
```

Fill in the table using the platform compatibility facts from the fact set.

Commit with the message: `Add Reference topic: Passkey Compatibility Reference`

---

## Self-check

1. Does each file use the correct template for its type?
2. Does the Task topic contain only steps — no background explanation, no reference data?
3. Can you find the minimum iOS version by scanning the Reference topic in under five seconds?

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
