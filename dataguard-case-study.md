# Before Sending Text to AI: A Practical Sensitive-Data Preflight

*VITAJU · DataGuard Local · Technical case study (documentation preview)*

## The everyday problem

A finance or operations team wants to use AI to draft an email, summarize a payment note, or tidy a spreadsheet export. The useful context is often mixed with email addresses, account-like numbers or other material that does not need to leave the company.

A review step **before** forwarding can reduce unnecessary exposure. The goal is not to declare the document safe; it is to make the review easier to perform and audit.

## Three steps for a reviewable workflow

1. Identify the smallest necessary text and inspect it locally for selected sensitive patterns.
2. Prefer metadata-only results when a review system does not need the original values. Where a revised draft is necessary, request redaction explicitly.
3. Review the original and draft, remove anything not required and obtain any applicable authorization before sending the minimum necessary content externally.

The proposed DataGuard Local contract locates selected patterns using positions, types and confidence; redaction is optional. It is not a compliance, identity or anonymization certification. See the [API reference](https://github.com/VITAJU-Nick/dataguard-local-preview/blob/main/API-REFERENCE.md).

## A fixed example you can inspect

The public documentation already contains a synthetic example with a quoted email address at a reserved invalid domain, and an IP-literal address. Its documented expected result contains two email findings, a masked draft of `Contact [REDACTED] and [REDACTED].`, and two important review flags:

- `safeForAI: false`
- `manualReviewRequired: true`

Read [example input](https://github.com/VITAJU-Nick/dataguard-local-preview/blob/main/example-input.json) and [documented expected output](https://github.com/VITAJU-Nick/dataguard-local-preview/blob/main/example-expected-output.json). These are documentation fixtures, not a live response.

Try opening the accompanying `dataguard-demo.html` offline: pick the contact note, payment-test note (using a [public Stripe test-card fixture](https://docs.stripe.com/testing)), or routine task; switch between metadata-only and masked-draft views. It contains only predetermined synthetic inputs and expected/illustrative outputs. It cannot accept text, upload a file, inspect real customer information or call an API. It makes no network calls during use. External documentation and feedback links only open when clicked.

## Where this approach stops

Pattern detection is bounded. Undetected and unsupported information may remain even when no finding is displayed. In production, a team also needs access control, data minimization, approval rules, operational monitoring and repeatable validation suited to its own environment.

No hosted API, production credentials or subscription is available from this preview. Core implementation is private. Read the [security boundaries](https://github.com/VITAJU-Nick/dataguard-local-preview/blob/main/SECURITY.md).

## Tell us about your use case

Which workflow could benefit most from a local preflight: finance document summaries, customer support, or development logs? What would be most helpful: finding types, positions, a redacted draft or an internal review checklist?

Leave [feedback on GitHub](https://github.com/VITAJU-Nick/dataguard-local-preview/issues). Please use invented examples only. Do not post real customer records, credentials, payment details, private logs or company secrets.

---

# 送資料給 AI 之前：先做敏感資訊檢查

*VITAJU · DataGuard Local · 技術應用案例（文件展示版）*

財務、行政及開發人員可能希望用 AI 整理文字、產出摘要或撰寫信件，卻不一定希望將電子郵件、付款資訊等一併傳給外部服務。

建議流程：

1. 先將內容縮減至必要範圍，於本機檢查支援的敏感資料樣式。
2. 只需辨識時，優先使用檢查摘要；確實需要草稿時才使用遮蔽模式。
3. 人工核對原文與遮蔽草稿，依公司權限、資料政策決定是否分享。

公開文件的合成郵件範例，預期辨識兩個電子郵件樣式並以 `[REDACTED]` 遮蔽，即使如此仍需要人工複核；`safeForAI` 為 false。遮蔽不等於匿名化、安全或合規，也不能保證偵測所有個資。

開啟附帶的 `dataguard-demo.html` 可在瀏覽器離線切換三組固定合成範例、比較摘要與遮蔽草稿。僅為文件例示，非即時檢測服務；不接受輸入或上傳，無 API 呼叫。

歡迎透過 [GitHub Issues](https://github.com/VITAJU-Nick/dataguard-local-preview/issues) 分享你希望改善的流程，僅使用虛構案例，勿提供真實個資、卡號、金鑰或機密。

目前尚未提供公開正式 API、付費訂閱或商用保證。核心程式仍為私人版本。
