# Proposed private local API

Documentation of the private candidate contract. It is **not an accessible public URL**.

Operation: inspect a single text input and return selected finding positions. Default mode: metadata only. Redact mode additionally returns a masked draft.

Request example: [example-input.json](example-input.json). Example local output: [example-expected-output.json](example-expected-output.json). All names, addresses and values in examples are illustrative.

Response:
- status describes supported pattern findings or review requirements.
- findings contain type, confidence and UTF-16 half-open offsets.
- safeForAI is always false, manualReviewRequired is always true.
- redactedText is supplied only on successful, explicitly requested redact mode; unknown data may remain.

Selected scopes: Taiwan citizen ID shape, Taiwan phone shape, email (including bounded ASCII quoted local parts and IPv4/IPv6 literals), payment card candidates, labeled bank-account candidates and selected secret-token patterns. Shape detection does not verify identity, account issuance, or deliverability.

The optional email-assignment input format represents one explicitly declared field; it preserves the label only when the complete value can be handled. Unstructured free text remains conservative because '=' can be part of a mailbox local part. Recognized invalid, incomplete or oversized inputs may be rejected without a draft.

Not a production API, no billing, and no access credentials provided.