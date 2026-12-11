# Lesson 1 — Glossary

**Lesson:** 1 — The Problem and the Solution

---

**Cognitive load** — The mental effort required to process and understand information. In documentation, high cognitive load means the reader must work too hard to find what they need. Good structure reduces cognitive load. The theory was developed by educational psychologist John Sweller in 1988. → [Cognitive load — Wikipedia](https://en.wikipedia.org/wiki/Cognitive_load)

**Hallucination** — When a large language model generates text that sounds plausible but is factually incorrect. Hallucination occurs when the model fills a gap in its knowledge with a confident guess rather than a retrieved fact.

**Intelligent Content Architecture** — A documentation design methodology that structures content into typed, templated topics with metadata, so the same source content can be reliably read by both human users and machine systems (search engines, AI assistants, retrieval tools). Based on Ann Rockley's concept of Intelligent Content: "content that is structurally rich and semantically categorized, and is therefore automatically discoverable, reusable, reconfigurable, and adaptable" (*Intelligent Content: A Primer*, Rockley & Cooper, XML Press, 2015). This course extends Rockley's framework to include AI and machine readability.

**Large language model** — An artificial intelligence system trained on vast amounts of text to predict and generate language. Examples include Claude, GPT-4, Gemini. Large language models can summarise, translate, draft, and answer questions from documents you provide.

**Machine readability** — The degree to which a machine system (search engine, AI assistant, content management tool) can reliably find, identify, and retrieve specific information from a document. Structured content with metadata is more machine-readable than unstructured text.

**Metadata** — Structured information that describes a piece of content — its type, subject, intended audience, and product. In documentation, metadata is typically written as YAML frontmatter at the top of a file, before the content begins.

**RAG (Retrieval-Augmented Generation)** — An AI architecture in which a large language model is given a set of documents to search at query time, then generates its answer from the retrieved content rather than from training data alone. Structured, typed content performs better in RAG systems.

**Retrieval failure** — When an AI assistant searches a document set and fails to find the correct passage to answer a query, either because the content is unstructured or because the relevant information is not clearly identified. Retrieval failure leads to hallucination.

**Knowledge cutoff** — An AI model's training data ends at a specific date. Any information after that date is unknown to the model unless it is provided in context. The model's internal knowledge does not update automatically — it reflects the state of the world at the time it was trained.

**Structured content** — Documentation that is organised into discrete, typed topics, each following a template, with metadata that identifies what the topic is and who it is for. The opposite of unstructured content (continuous prose with mixed information types).

---

## Further reading

**"Attention Is All You Need"** — Vaswani et al., Google Brain, 2017. The research paper that introduced the Transformer architecture — the technical foundation of modern large language models including Claude, GPT-4, and Gemini. You do not need to read the mathematics to find this useful: the abstract and introduction are readable and explain why the architecture was a breakthrough.

[https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)

**Transformer (machine learning model)** — Wikipedia article explaining the Transformer architecture in accessible language: what it is, why it was different from earlier sequence models, and why it became the basis for modern large language models.

[https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model))

**"ChatGPT sets record for fastest-growing user base"** — Reuters, 1 February 2023. Reports the UBS analyst finding that ChatGPT reached 100 million users in approximately two months — faster than any consumer application in history, including TikTok (9 months) and Instagram (2.5 years).

[https://www.reuters.com/technology/chatgpt-sets-record-fastest-growing-user-base-analyst-note-2023-02-01/](https://www.reuters.com/technology/chatgpt-sets-record-fastest-growing-user-base-analyst-note-2023-02-01/)

**"Cognitive Load During Problem Solving: Effects on Learning"** — John Sweller, *Cognitive Science*, vol. 12, no. 2, pp. 257–285, 1988. The original paper that introduced Cognitive Load Theory. Sweller showed that the design of instructional material directly affects how much mental effort learners must spend on processing structure rather than understanding content. The paper is available through academic databases (Google Scholar, ResearchGate) by searching the title and author.

[Cognitive load — Wikipedia](https://en.wikipedia.org/wiki/Cognitive_load)

**Intelligent Content: A Primer** — Ann Rockley & Charles Cooper, XML Press, 2015. The foundational book on intelligent content — the methodology this course is built on. Rockley coined the term and defines intelligent content as "structurally rich and semantically categorized" content that is automatically discoverable, reusable, reconfigurable, and adaptable.

[https://xmlpress.net/publications/intelligent-content/](https://xmlpress.net/publications/intelligent-content/)

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
