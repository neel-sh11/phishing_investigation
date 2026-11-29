# PH-002 — Delivery Notification Fraud

## 1. Case Summary

| Field | Details |
|---|---|
| Case ID | PH-002 |
| Scenario | Delivery notification fraud (redelivery fee scam) |
| Evidence type | Simulated phishing email |
| Status | Completed |
| Severity | Medium (no user interaction recorded; a fee payment page could capture card details) |
| **Verdict** | **PHISHING** |
| **Confidence** | **High (within simulated evidence)** |

---

## 2. Email Overview

| Item | Details |
|---|---|
| Claimed sender | Parcel Delivery Support `<support@parcel-notification.example.invalid>` |
| Recipient | `customer@example.com` |
| Date | Wed, 25 Nov 2026 09:15:00 +0530 |
| Subject | Delivery Attempt Failed - Action Required |
| Main lure | Failed parcel delivery (incomplete address) |
| Requested action | Confirm address and pay a redelivery processing fee |
| Deadline | 12 hours, with a threat that the parcel is returned |

---

## 3. Header and Authentication Analysis

### 3.1 Sender identity

| Header | Domain | Matches visible From? |
|---|---|---|
| From | `parcel-notification.example.invalid` | — |
| Return-Path | `bulk-mail.example.net` | No |
| Message-ID | `bulk-mail.example.net` | No |
| First Received hop | `bulk-mail.example.net` (198.51.100.25) | No |

### 3.2 Authentication results

| Mechanism | Result | Authenticated domain | Observation |
|---|---|---|---|
| SPF | PASS | `bulk-mail.example.net` | The sending host is authorised for its own domain |
| DKIM | PASS | `bulk-mail.example.net` | Valid signature from the same bulk-mail domain |
| DMARC | FAIL | — | Both authenticated domains differ from the visible From domain (alignment failure) |

**Why this matters:** SPF and DKIM passed, yet the email is still untrustworthy. The sender authenticated *its own* domain, not the delivery brand shown to the reader. DMARC alignment catches this.

All results are simulated training evidence. Raw headers: [`PH_002_header.txt`](../evidence/header/PH_002_header.txt).

---

## 4. Indicators

| # | Indicator | Strength |
|---|---|---|
| 1 | DMARC alignment failure despite SPF and DKIM pass | Strong |
| 2 | Unexpected request to pay a redelivery fee | Strong |
| 3 | Sender domain (`parcel-notification`) and link domain (`parcel-redelivery`) differ | Moderate |
| 4 | No carrier name, tracking number or order details | Moderate |
| 5 | 12-hour deadline and fear of parcel return | Moderate |
| 6 | HTTPS link on an unrelated hostname | Weak (HTTPS does not prove legitimacy) |
| 7 | Generic greeting ("Dear Customer") | Weak |

URL details: [`PH_002_url_analysis.md`](../evidence/url_analysis/PH_002_url_analysis.md).

---

## 5. Verdict and Reasoning

**Verdict: PHISHING. Confidence: High (within simulated evidence).**

The email impersonates a delivery service, creates time pressure and asks for a payment through a link on an unrelated domain, with no tracking details. The authentication result shows the sending infrastructure is not the claimed brand.

---

## 6. MITRE ATT&CK Mapping (Indicative)

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Defense Evasion | Impersonation | T1656 |

Confirm IDs against the current ATT&CK release.

---

## 7. Recommended Actions (If This Were a Live Case)

| Phase | Action |
|---|---|
| Immediate | Do not open the link or pay the fee; quarantine and remove the message |
| Immediate | Block the link domain and sender at the gateway and proxy (live indicators only) |
| If the fee was paid or card data entered | Contact the card issuer, request a block or reissue, and monitor statements |
| Follow-up | Verify any real parcel through the carrier's official website using the tracking number from the retailer |
| Prevention | Awareness on delivery scams; gateway rules that flag DMARC failures from delivery-themed senders |

---

## 8. Limitations

- Evidence is simulated.
- The From domain is a reserved `.invalid` name, so no real DMARC policy could be queried.
- No live website, DNS, redirect chain or reputation check was performed.

---

## 9. Evidence Index

- Sample: [`PH_002_delivery_notification.eml`](../Sample/PH_002_delivery_notification.eml)
- Headers: [`PH_002_header.txt`](../evidence/header/PH_002_header.txt)
- URL analysis: [`PH_002_url_analysis.md`](../evidence/url_analysis/PH_002_url_analysis.md)
- IOCs: [`PH_002_IOCs.md`](../evidence/PH_002_IOCs.md)
- Method: [`methodologies.md`](../evidence/methodologies.md)
