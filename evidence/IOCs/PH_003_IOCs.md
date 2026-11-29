# PH-003 — Indicators of Compromise

## Case Information

- Case ID: PH-003
- Scenario: Business invoice fraud (BEC)
- Evidence type: Simulated BEC attempt

## Technical Indicators (Defanged)

| Type | Indicator | Source | Confidence |
|---|---|---|---|
| Sender address | `accounts[@]global-supplies[.]example[.]invalid` | From header | Medium (failed DMARC alignment) |
| Return-Path | `bounce[@]external-mail[.]example[.]net` | Envelope sender | High |
| Sending domain | `external-mail[.]example[.]net` | Return-Path, Message-ID, SPF and DKIM domain | High |
| Source IP | `192[.]0[.]2[.]80` | First Received hop | High |
| Message-ID | `<invoice.20261125.100000@external-mail[.]example[.]net>` | Header | Medium |
| Subject | Urgent: Updated Payment Details for Invoice INV-2026-1042 | Header | Low (can change between campaigns) |

## Business Fraud Indicators

| Indicator | Detail |
|---|---|
| Invoice reference | INV-2026-1042 (fictional) |
| Payment-detail change | Unexpected supplier banking update |
| Time pressure | 24-hour deadline |
| Reply invitation | "Reply to this email" is the only contact route |
| Sender alignment | Authenticated domain does not align with the visible From domain |

## Security Notes

- All evidence is simulated. The source IP is in a documentation-only range (RFC 5737) and the invoice reference is fictional.
- No actual bank account or payment destination was provided.
- The email has no URL and no attachment, so detection depends on header and business-process indicators.

All indicators are simulated and must not be used as production threat intelligence or blocklist entries.
