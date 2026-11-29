# PH-002 — Indicators of Compromise

## Case Information

- Case ID: PH-002
- Scenario: Delivery notification fraud
- Evidence type: Simulated

## Indicators (Defanged)

| Type | Indicator | Source | Confidence |
|---|---|---|---|
| Sender address | `support[@]parcel-notification[.]example[.]invalid` | From header | Medium (failed DMARC alignment) |
| Return-Path | `bounce[@]bulk-mail[.]example[.]net` | Envelope sender | High |
| Sending domain | `bulk-mail[.]example[.]net` | Return-Path, Message-ID, SPF and DKIM domain | High |
| Source IP | `198[.]51[.]100[.]25` | First Received hop | High |
| Message-ID | `<delivery.20261125.091500@bulk-mail[.]example[.]net>` | Header | Medium |
| URL | `hxxps://parcel-redelivery[.]example[.]invalid/fee?id=PH002` | Email body | High |
| Hostname | `parcel-redelivery[.]example[.]invalid` | URL analysis | High |
| Subject | Delivery Attempt Failed - Action Required | Header | Low (can change between campaigns) |

## Security Notes

- The sender impersonates a parcel delivery service.
- The email requests an address confirmation and a redelivery fee.
- SPF and DKIM passed for the bulk-mail domain, but DMARC failed because neither aligns with the visible From domain.
- The sender domain and the link domain are different.
- The source IP belongs to a documentation-only range (RFC 5737).

All indicators are simulated and must not be used as production threat intelligence or blocklist entries.
