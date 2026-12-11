ROLE: You are a technical writer specializing in authentication features for consumer software products.

CONTEXT: The product is SecurePath, version 4.2. The feature is passkey sign-in. The audience is end users. The fact to document: passkey sign-in works offline because the challenge-response authentication happens entirely on the device. The WebAuthn Level 2 standard does not require a network connection for the sign-in step itself. An internet connection is required only for the initial passkey enrollment.

TASK: Write a Q&A topic that answers the question: "Does passkey sign-in work without an internet connection?" The topic format is: a YAML frontmatter block (type: qa, subject: passkeys), a title that is the question verbatim, and a body that is the self-contained answer.

CONSTRAINTS: The answer must be self-contained — a reader who sees only the answer paragraph, with no surrounding context, must be able to act on or understand it. Do not add numbered steps. Do not cross-reference other topics. Do not add caveats beyond the facts provided. Answer length: one to three sentences.
