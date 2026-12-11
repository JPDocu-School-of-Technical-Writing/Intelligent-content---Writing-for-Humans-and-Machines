# Lesson 3 — Glossary

**Lesson:** 3 — The Four Information Types

---

**Atomicity** — The property of a Q&A topic where both the question and the answer are self-contained: the question asks exactly one thing, and the answer is complete enough to act on without reading any surrounding context. Atomicity is what makes Q&A topics reliable in AI retrieval systems.

**Concept topic** — A documentation topic type that answers the question "what is this?" Contains a Summary, an Overview, and an Example. Does not give instructions or list values. Purpose: provide the background knowledge a reader needs before taking action.

**DITA (Darwin Information Typing Architecture)** — The industry standard for topic-based authoring, defining three primary topic types (Concept, Task, Reference). The information model in this course extends DITA by adding the Q&A type.

**Information type** — The classification of a piece of content based on what kind of question it answers. This course uses four information types: Concept, Task, Reference, and Q&A. The information type determines the topic's template, structure, and rules.

**Prerequisites** — The section of a Task topic that lists everything the reader must have or have done before starting the procedure. Prerequisites prevent failure by ensuring the reader knows upfront what is needed: a minimum software version, an active account, a configured dependency.

**Q&A topic** — A documentation topic type that answers one specific question with one self-contained answer. Designed for AI retrieval: the entire passage is the answer, so a retrieval system can return it directly without inference.

**RCTC (Role, Context, Task, Constraints)** — A structured prompting framework for working with AI tools. Maps to the four information types: Context = Concept (background), Task = Task (procedure), Constraints = Reference (lookup values). The RCTC pair (question + constrained answer) = Q&A.

**Reference topic** — A documentation topic type that answers the question "what are the values or options?" Contains a Summary and a table or structured list. Used for compatibility matrices, error code tables, parameter definitions. Designed for scanning, not reading.

**Task topic** — A documentation topic type that answers the question "how do I do this?" Contains a Summary, Prerequisites, numbered Steps (each one action, with intermediate Results where applicable), and a final Result. The reader follows steps in order to reach a reproducible outcome.

**Template** — The fixed structure that every topic of a given type follows. Templates define what sections are required, what order they appear in, and what each section contains. Templates make navigation predictable for humans and retrieval reliable for machines.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
