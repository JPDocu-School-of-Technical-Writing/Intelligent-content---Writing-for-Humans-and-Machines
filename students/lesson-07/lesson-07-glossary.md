# Lesson 7 — Glossary

**Lesson:** 7 — Metadata and Machine Readability

---

**API (Application Programming Interface)** — A defined set of rules that allows one piece of software to communicate with another. An API specifies what requests can be made, in what format, and what responses to expect. In this course, the term refers to REST APIs — web-based interfaces that software systems use to exchange data over HTTP.

**Audience field** — A YAML frontmatter field that declares who a topic is written for. Allows a retrieval system to filter results by reader type — for example, returning `end-user` topics to end users and `developer` topics to developers, even when both cover the same feature.

**Dublin Core Metadata Initiative (DCMI)** — An international standards body that defines a set of fifteen metadata elements for describing digital resources. First published in 1995. Two of its elements — `dc:type` (the nature of the content) and `dc:subject` (what the content covers) — are the basis for the `type` and `subject` fields in this course's metadata schema. Used in web pages, library catalogues, academic repositories, and documentation systems worldwide. Source: dublincore.org.

**Endpoint** — A specific URL in a REST API that accepts requests and returns responses. Each endpoint represents one operation — for example, `GET /users` returns a list of users, `POST /users` creates a new one. The OpenAPI Specification defines every endpoint of an API in a single machine-readable file.

**REST (Representational State Transfer)** — An architectural style for building web APIs. A REST API communicates over HTTP using standard methods — GET to retrieve data, POST to create, PUT to update, DELETE to remove. REST APIs are the most common type of API documented with the OpenAPI Specification.

**Field** — A single key-value pair in a YAML frontmatter block. Each field has a name (the key) and a value: `type: task`. Fields are the atomic units of metadata.

**Frontmatter** — A YAML block at the top of a Markdown file, enclosed between two lines of triple dashes (`---`), that stores metadata about the file. Frontmatter is not rendered as visible content — it is processed by tools and retrieval systems.

**HTML (HyperText Markup Language)** — The standard language for creating web pages. HTML uses angle-bracket tags to mark up content: `<h1>Title</h1>`, `<p>Paragraph</p>`. Static site generators like MkDocs convert Markdown files into HTML to produce a web-ready documentation site. Defined by the W3C (World Wide Web Consortium).

**Machine readability** — The property of content that allows a computer to identify, classify, and process it reliably without human interpretation. Metadata increases machine readability by providing explicit labels that a machine can read without inferring from content.

**Metadata** — Structured information about a piece of content. In documentation, metadata describes the topic (type, subject), the audience, and the product version. Metadata does not appear in the rendered document — it lives in frontmatter and is consumed by retrieval systems, search engines, and publishing tools.

**Minimum viable schema** — The smallest set of metadata fields that provides sufficient information for a machine to correctly identify and serve a topic. This course uses four fields: `type`, `subject`, `audience`, `product`.

**MkDocs** — A free, open-source static site generator designed for documentation. Takes Markdown files as input and produces a complete HTML website. Covered in detail in Lesson 8. Source: mkdocs.org.

**Product field** — A YAML frontmatter field that declares the product name and version a topic applies to. The fix for the knowledge cutoff problem: when a new product version ships, old topics remain tagged with the previous version and new topics are tagged with the new version. The retrieval system can then distinguish between them.

**Subject field** — A YAML frontmatter field that declares what feature or domain a topic covers. Allows retrieval systems to narrow results by topic area before reading topic content.

**Static site generator** — A tool that converts plain text source files (usually Markdown) into a complete HTML website without server-side processing — the HTML is generated once and served as static files. Covered in detail in Lesson 8.

**Type field** — A YAML frontmatter field that declares the topic type (`concept`, `task`, `reference`, `qa`). The most important metadata field: it tells the retrieval system what kind of information the topic contains — background knowledge, a procedure, lookup data, or a direct answer.

**YAML (YAML Ain't Markup Language)** — A human-readable format for writing structured data. The name is a recursive acronym — the word YAML appears in its own definition — and it signals what YAML is not: unlike HTML or XML, it uses no angle brackets or tags. A YAML statement is a key, a colon, and a value: `type: task`. YAML is used for frontmatter in Markdown files and for the OpenAPI Specification because it can be read and edited by a human without special tools, and parsed reliably by a machine.

**XML (Extensible Markup Language)** — A structured markup language that uses angle-bracket tags to define and nest data elements. Unlike HTML, XML's tags are user-defined: the author decides what elements exist and what they mean. DITA uses XML as its file format, with predefined topic type schemas enforced at the authoring tool level. Defined by the W3C. Covered in depth in Lesson 10.

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
