# PH-001 — Indicators of Compromise

## Case Information

- Case ID: PH-001
- Scenario: Banking impersonation
- Evidence type: Simulated

## Indicators (Defanged)

| Type | Indicator | Source | Confidence |
|---|---|---|---|
| Sender address | `security[@]securebank[.]example[.]com` | From header | Medium (failed DMARC, likely spoofed) |
| Return-Path | `bounce[@]mailer[.]example[.]net` | Envelope sender | High |
| Sending domain | `mailer[.]example[.]net` | Return-Path, Message-ID, Received | High |
| Source IP | `203[.]0[.]113[.]45` | First Received hop | High |
| Message-ID | `<20261123.103000.12345@mailer[.]example[.]net>` | Header | Medium |
| URL | `hxxp://securebank[.]example[.]com[.]verify-account[.]invalid/login` | Email body | High |
| Registrable domain | `verify-account[.]invalid` | URL analysis | High |
| Subject | Urgent: Your Account Has Been Temporarily Restricted | Header | Low (can change between campaigns) |

## Security Notes

- The sender impersonates a bank and requests account verification.
- SPF failed, no DKIM signature was present and DMARC failed.
- The URL uses a lookalike subdomain on an unrelated registrable domain.
- The source IP belongs to a documentation-only range (RFC 5737).

All indicators are simulated and must not be used as production threat intelligence or blocklist entries.
