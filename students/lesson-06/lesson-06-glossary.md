# Lesson 6 — Glossary

**Lesson:** 6 — Authoring the Q&A Topic

---

**Knowledge cutoff** — The date after which a language model has no information. The model is trained on data up to a fixed point in time; anything that changes, is published, or is released after that date is unknown to it. All major AI providers document their models' knowledge cutoff dates: OpenAI publishes cutoff dates per GPT model on platform.openai.com; Anthropic documents Claude's knowledge cutoff at anthropic.com/claude; Google documents Gemini's knowledge cutoff in its model documentation. The knowledge cutoff is a core reason documentation systems need to stay current and machine-readable — a RAG system retrieves your content to supplement what the model does not know.

**Knowledge base** — A structured collection of documents, topics, and content that a RAG system searches when answering a query. The knowledge base is the external memory the system retrieves from — separate from what the language model learned during training. Your documentation system is the knowledge base; the topics you author are what the RAG system retrieves.

**Atomicity** — The property of a Q&A topic where the question asks exactly one thing and the answer is fully self-contained. A Q&A topic is atomic when a reader who receives only the answer paragraph — with no title, no document context, no surrounding topics — can understand and act on it.

**Chunk** — The unit of text a retrieval system returns in response to a query. A chunk is typically one paragraph, section, or topic — not the whole document. AI retrieval systems return chunks, not documents. A Q&A topic is designed to be a perfect chunk: the entire passage is the answer.

**Non-atomic answer** — An answer that is incomplete without additional context. Signs of a non-atomic answer: "as described in the previous section", "see the compatibility topic for details", "this depends on what was configured in step 3." These cross-references break atomicity and cause retrieval failure.

**Q&A topic** — A documentation topic type that answers one specific question with one self-contained answer. The question is the topic title. The answer is the topic body, written as one to three sentences that are complete without any surrounding context. Designed for AI retrieval.

**RAG (Retrieval-Augmented Generation)** — An AI architecture where the model retrieves relevant passages from a document set and uses them to answer a query, rather than relying solely on training data. Structured content with atomic Q&A topics performs significantly better in RAG systems than unstructured prose.

**Retrieval failure** — The condition where an AI retrieval system returns an incomplete or incorrect passage because the source content lacks the structure to make the right chunk findable and self-contained. The Q&A topic type is specifically designed to prevent retrieval failure.

**Scope control** — The practice of ensuring a Q&A question asks exactly one specific thing. Too broad: "How do passkeys work in SecurePath?" (requires a Concept topic). Too narrow: a question that belongs in a Reference table cell. Correct scope: one question, answered in one to three self-contained sentences.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
