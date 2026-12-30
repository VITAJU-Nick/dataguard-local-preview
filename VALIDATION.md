# Private candidate validation snapshot | V1.2

All results below are local engineering tests with synthetic public benchmarks or predeclared synthetic cases, not customer production traffic.

| Evidence | Result |
|---|---:|
| Official provider/developer public vectors | 93/93 after improvement (previously 88/93) |
| Additional declared edge cases | 30/30 |
| Internal automated tests | 417/417 |
| Independently frozen oracle | 1,280/1,320 exact cases |
| Supported positive spans uncovered in original oracle | 0/1,100 |
| Independent negative cases flagged | 0/420 |
| Presidio public synthetic records processed | 1,500/1,500 |
| In-scope Presidio email + card gold spans | 185/185 exact |
| Maximum local workload, 4 concurrent | 40/40 responses, p95 24.22ms |

Important: the 40 non-exact independent cases reflect deliberate conservative overmasking of ambiguous free-text email assignments; exact-boundary accuracy is not perfect. No unsupported-sensitive-span or all-PII claim. Performance is local only; no production SLA.

External public test references: [Braintree testing](https://developer.paypal.com/braintree/docs/reference/general/testing/node#credit-card-numbers), [Adyen test cards](https://docs.adyen.com/development-resources/test-cards-and-credentials/test-card-numbers/), [JSON Schema email fixture](https://github.com/json-schema-org/JSON-Schema-Test-Suite/blob/main/tests/draft2020-12/optional/format/email.json), [Presidio research synthetic dataset](https://github.com/data-privacy-stack/presidio-research/blob/main/data/synth_dataset_v2.json).

A V1.1 same-case local comparison against three open-source alternatives was completed; V1.2 reproduces its 185/185 in-scope public gold-span result. This is not proof of market demand or superiority across all formats.