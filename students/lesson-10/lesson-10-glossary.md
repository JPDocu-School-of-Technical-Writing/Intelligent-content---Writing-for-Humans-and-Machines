# Lesson 10 — Glossary

**Lesson:** 10 — Advanced Topics: DITA and CCMS

---

**CCMS (Component Content Management System)** — An authoring and content management platform designed for large-scale, multi-author, multi-language documentation. Manages individual topics as versioned components with workflow status, tracks content reuse, integrates with translation management systems, and publishes to multiple output formats from a single source. Major platforms: Heretto, Paligo, OpenText Tridion Docs, Ixiasoft DITA CMS, Componize.

**CI/CD pipeline (Continuous Integration / Continuous Delivery)** — An automated software development workflow that builds, tests, and deploys code changes on every commit. In a Docs-as-Code workflow, documentation changes can be validated and published through the same CI/CD pipeline as software code — enabling automated checks, versioned releases, and consistent deployments.

**Conref (content reference)** — A DITA reuse mechanism that allows one topic to reference — not copy — a specific element (paragraph, step, or phrase) from another topic by ID. When the source element is updated, all topics that reference it are updated automatically. Eliminates duplication in product families with shared content.

**DITA (Darwin Information Typing Architecture)** — An open standard for topic-based authoring maintained by the OASIS consortium. Defines Concept, Task, and Reference topic types in XML schemas that enforce structure at the authoring tool level. The enterprise formalization of the information model taught in this course. Originated at IBM in the 1990s.

**DITA map** — An XML file that defines the topic hierarchy, navigation, and output deliverables for a DITA content set. The DITA equivalent of the directory structure used in this course. A single DITA map can generate a PDF, HTML website, and mobile help system from the same set of topics.

**Docs-as-Code** — See Lesson 4 glossary.

**Fortress Model** — A documentation system architecture where documentation is authored and managed in a separate, proprietary environment, disconnected from the product development workflow. Named for the isolation it creates between documentation and development. Appropriate for large teams with compliance, translation, and multi-format output requirements. Inappropriate for small development-integrated teams.

**Multi-channel publishing** — The practice of generating multiple output formats (PDF, HTML, mobile help, ePub) from the same source content. Enabled by the separation of content from formatting in XML-based authoring. A core CCMS capability.

**OASIS consortium (Organization for the Advancement of Structured Information Standards)** — An international non-profit standards body that develops and publishes open standards for information technology. Maintains DITA and DocBook. DITA 1.3 was ratified as an OASIS standard in 2015. Source: oasis-open.org.

**Oxygen XML Editor** — A commercial XML authoring tool widely used for DITA documentation. Provides a guided authoring interface that enforces DITA XML schemas, integrated topic management, and direct connection to CCMS platforms. The industry-standard desktop tool for large-scale DITA authoring. Source: oxygenxml.com.

**Single-source publishing** — The practice of maintaining one set of source topics and generating multiple deliverables from them. Eliminates version drift between formats and reduces maintenance overhead when content is updated.

**Topic-level version control** — The CCMS capability to track the version history of individual topics independently of the full documentation set. Allows a single topic to be updated and published without creating a new version of every other topic.

**Translation management system (TMS)** — A platform for managing the translation of content into multiple languages. Accepts source content, routes it to translators (human or machine), tracks translation status, and returns translated files. CCMS platforms integrate with TMS systems to enable multi-language publishing from a single source. Major platforms: SDL Trados, memoQ, Phrase (formerly Memsource).

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
