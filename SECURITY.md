# Security boundaries and responsible reporting

DataGuard is designed for local/manual review; this public repository contains documentation only. There is no hosted inspection endpoint or paid service.

- No external identities, production tenant isolation, cloud cost controls or SLA have been certified.
- Even a no-supported-pattern result is not proof of safe publication or anonymization. Names, addresses, unknown PII, obfuscation and unsupported formats may remain.
- Redacted drafts can still contain sensitive material. Human review is always required before forwarding. Use metadata mode where raw text need not be returned.
- Exact ambiguous free-text email boundaries cannot always be determined; the candidate intentionally masks conservatively. Explicit assignment grammar is optional when the caller actually knows the field syntax.
- This is not legal, compliance, PCI or privacy certification.

Please do not submit real customer records, card numbers, secrets, sample logs, credentials or vulnerabilities containing private data to public Issues. Describe the observed behavior with invented records or public standards fixtures instead.