# Lesson 9 — Exercise: Rate Your Documentation

**Lesson:** 9 — Course Synthesis
**Deliverable:** A completed quality rating table and a two-sentence self-assessment

You will evaluate the documentation set you built in this course against eleven professional quality attributes — from both a human and a machine reader perspective — give each a score from 1 to 10, and write a focused self-assessment based on your lowest-scoring attribute.

> **Before you start:** You cannot do this exercise if you have not completed Exercises 4–7 and authored at least three topic files. (Setting Up the Project through Metadata and Machine Readability.)

---

## Background

Information architecture gives you two things: the ability to produce structured content, and the ability to evaluate it. This exercise applies the second skill to the documentation set you built. You are not evaluating someone else's work — you are applying a professional quality standard to your own output and naming what needs to change.

---

## Step 1 — Open your documentation

Open your GitHub repository. You will evaluate the documentation set as a whole — not a single topic. Think across all the topic files you authored: Task topics, Concept topics, Reference tables, and Q&A pairs.

---

## Step 2 — Rate your documentation

For each attribute, read the human and machine definitions. Then give your documentation set a rating from 1 to 10.

**1** = this attribute is severely lacking across most of my topics.
**10** = every topic in my set meets this standard.

| Attribute | For the human reader | For the machine reader | Your rating (1–10) |
|---|---|---|---|
| **Helpful** | Reader can act on the topic immediately without looking elsewhere | Topic is self-contained: retrievable as a complete answer without surrounding context | |
| **Comprehensive** | No gaps that force the reader to search for missing information | No coverage gaps that cause retrieval failure and push the AI to generate from training data | |
| **Searchable** | Headings and keywords match the terms readers actually search for | Metadata identifies the topic type, subject, audience, and product without reading the body | |
| **Visual** | Diagrams, screenshots, and tables are used where text alone is insufficient | Every visual element that carries meaning has a text equivalent the machine can read | |
| **Usable** | Specific information is findable without reading the whole topic | Each topic is atomic: understandable as a retrieved chunk without adjacent context | |
| **Readable** | Short sentences, plain language, no unnecessary jargon | Clean, unambiguous prose is processed more accurately by a language model | |
| **Reliable** | Accurate and current: reader can follow it and trust it will work | Errors propagate — an AI system retrieves and presents unreliable content with the same confidence as correct content | |
| **Grammatically Correct** | No errors that break comprehension or undermine trust | Grammatical ambiguity reduces the precision of retrieval results | |
| **Translatable** | No idioms or sentence structures that only work in one language | Idiomatic writing is harder for a language model to process accurately | |
| **Accessible** | Screen reader compatible; alt text on images; labelled tables | Explicit markup and text equivalents are required for reliable machine parsing | |
| **Appropriate Tone** | Language matches the product, audience, and context throughout | AI-generated content most commonly fails here — in register, not in factual accuracy | |

---

## Step 3 — Apply the LAST check to one topic

Choose the topic you rated lowest overall. Apply the LAST check to that topic.

| Check | What to look for | Pass or fail? |
|---|---|---|
| **L — Labels** | All headings match the template exactly | |
| **A — Active voice** | Every step is an imperative verb phrase | |
| **S — Steps** | Each step contains exactly one action | |
| **T — Terminology** | Product and feature names are consistent throughout | |

If you find a failure, write down exactly what it is — not "terminology is inconsistent" but "step 2 uses 'the app' instead of 'SecurePath'."

---

## Step 4 — Write your self-assessment

Look at your lowest-rated attribute. Write exactly two sentences:

**Sentence 1:** One thing the documentation set does well — specific to a section, attribute, or topic type.

**Sentence 2:** One specific improvement you would make — naming the attribute, the topic, the section, or the field that needs to change, and what the change would be.

**Example:**
> The YAML frontmatter across all topics consistently includes all four required fields, making the documentation set highly searchable for a machine reader. Step 3 of the passkey setup topic combines two actions ("open Settings and tap Security") and should be split into two separate steps, which would raise the Usable rating.

---

## Questions or comments?

Post your completed rating table and self-assessment in the course Q&A forum. The instructor reviews and responds there.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*FICTIONAL DOCUMENT — SecurePath is a fictional product created for educational purposes.*
