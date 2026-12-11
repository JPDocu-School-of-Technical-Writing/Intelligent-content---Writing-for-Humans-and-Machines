# Lesson 8 — Glossary

**Lesson:** 8 — Publishing: Human Guide + RAG

---

**Chunk** — The unit of text a retrieval system processes and stores. In a RAG pipeline, documents are split into chunks before embedding. Topic-based content chunks naturally at topic boundaries, producing complete, self-contained passages that perform better in retrieval than arbitrary splits of unstructured prose.

**Embedding** — A numerical representation of a text passage that encodes its semantic meaning as a vector of numbers. Similar passages produce similar vectors. The RAG pipeline converts both the document chunks and the user's query into embeddings, then measures similarity between them to find the most relevant chunks.

**GitHub Pages** — A free static site hosting service built into GitHub. When a repository is configured for GitHub Pages, GitHub serves the site's HTML files at a public URL (`username.github.io/repository-name`). MkDocs can deploy directly to GitHub Pages with a single command.

**MkDocs** — A free, open-source static site generator designed for documentation. Reads Markdown files from a configured docs/ directory, converts them to HTML, and generates a complete website with navigation, search, and consistent styling. Configured via a `mkdocs.yml` file at the repository root.

**mkdocs.yml** — The MkDocs configuration file. Specifies the site name, the docs directory, the theme, and optionally the navigation structure. Placed at the root of the repository.

**Pipeline** — A sequence of steps where the output of one step becomes the input to the next. In this course: the MkDocs pipeline (Markdown files → HTML → GitHub Pages) and the RAG pipeline (documents → chunks → embeddings → vector store → retrieval → answer).

**RAG (Retrieval-Augmented Generation)** — An AI architecture where a large language model is connected to a document set. At query time, relevant passages are retrieved from the document set and provided to the model as grounded context, reducing hallucination and enabling specific, accurate answers from current source content.

**Repurposing formula** — A content strategy principle: one source document, plus a new format, plus a new target audience, equals a new deliverable. Applied in this course: one docs/ folder (source) → HTML website (human deliverable) + RAG knowledge base (machine deliverable).

**Semantic similarity** — The degree to which two pieces of text share meaning, independent of the exact words used. A retrieval system using semantic similarity can match a user's question to relevant documentation passages even when the question uses different words than the answer. Measured by comparing embedding vectors. Source: Karpukhin et al., "Dense Passage Retrieval for Open-Domain Question Answering" (2020).

**Static site generator** — A tool that converts plain text source files (usually Markdown) into a complete HTML website. Unlike a content management system, there is no server-side processing — the HTML is pre-generated and served as static files.

**Vector database** — A storage system designed for embeddings. Accepts vectors as input and returns the most similar vectors in response to a query vector. The search component of the RAG pipeline — where the user's question embedding is matched to the most semantically similar document chunks. Also called a vector store in some frameworks (LangChain, LlamaIndex).

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
