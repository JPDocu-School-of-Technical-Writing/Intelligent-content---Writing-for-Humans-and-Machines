# Lesson 7 — Exercise: Tag Two Topics

**Lesson:** 7 — Metadata and Machine Readability
**Deliverable:** Two Markdown files in your GitHub repository with correct YAML frontmatter blocks

You will add YAML frontmatter metadata to two topic files you authored in earlier exercises — one Task topic and one Q&A topic — and verify that the metadata alone answers four questions about each topic without reading the topic body.

> **Before you start:** You cannot do this exercise if you have not completed Exercises 5 and 6 and filed at least one Task topic and one Q&A topic in your documentation repository. (Authoring Task and Concept Topics; Authoring the Q&A Topic.)

---

## Background

Metadata is structured information about a topic — stored in a YAML frontmatter block at the top of the file. It tells a machine what the topic is, who it is for, and what product it documents. This exercise adds metadata to two topics you already wrote.

> **Note:** When you view a Markdown file on GitHub, the frontmatter block is visible — GitHub shows the raw file. When MkDocs publishes the file as a web page, the frontmatter does not appear. This is expected behaviour.

---

## The minimum viable schema

| Field | Purpose | Allowed values for this project |
|---|---|---|
| `type` | The topic type | `concept`, `task`, `reference`, `qa` |
| `subject` | What the topic covers | `passkeys` |
| `audience` | Who the topic is for | `end-user` |
| `product` | The product and version | `securepath-4.2` |

The frontmatter block goes at the very top of the file, before the first `#` heading:

```yaml
---
type: [value]
subject: [value]
audience: [value]
product: [value]
---
```

---

## Step 1 — Tag your Task topic

Open one of the Task topics you authored in the previous exercise. Add a complete frontmatter block.

The correct `type` value for a Task topic is `task`.

Commit with the message: `Add metadata frontmatter to [topic title]`

---

## Step 2 — Tag your Q&A topic

Open one of the Q&A topics you authored in the previous exercise. If the Q&A template already added `type: qa` and `subject: passkeys`, add the two missing fields (`audience` and `product`).

The correct `type` value for a Q&A topic is `qa`.

Commit with the message: `Add complete metadata frontmatter to [topic title]`

---

## Self-check — the design principle

After completing both tags, apply the design principle check to each file:

> Read only the frontmatter block — the four lines between the dashes. Do not read the topic title or the body. Based only on those four fields, can you answer these questions?

| Question | Field that answers it |
|---|---|
| What kind of information is in this topic? | `type` |
| What feature does it cover? | `subject` |
| Who should read this topic? | `audience` |
| Which version of the product does this apply to? | `product` |

If you can answer all four questions from the frontmatter alone, the metadata is complete.

If any question requires you to read the title or body, the frontmatter is incomplete — and a machine would have the same problem.

---

## Bonus — tag the Concept topic

If you have time: add frontmatter to the Concept topic from the previous exercise. The correct `type` value is `concept`.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
