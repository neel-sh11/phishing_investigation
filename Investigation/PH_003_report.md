# PH-003 — Business Invoice Fraud

## 1. Case Summary

| Field | Details |
|---|---|
| Case ID | PH-003 |
| Scenario | Business invoice fraud (Business Email Compromise, BEC) |
| Evidence type | Simulated BEC attempt |
| Status | Completed |
| Severity | High (targets the finance team; success would redirect a payment) |
| **Verdict** | **SUSPECTED BEC / PAYMENT REDIRECTION FRAUD** |
| **Confidence** | **High (within simulated evidence)** |

Final confirmation in a live case requires out-of-band verification with the real supplier.

---

## 2. Email Overview

| Item | Details |
|---|---|
| Claimed sender | Accounts Department `<accounts@global-supplies.example.invalid>` |
| Recipient | `finance@company.example` |
| Date | Wed, 25 Nov 2026 10:00:00 +0530 |
| Subject | Urgent: Updated Payment Details for Invoice INV-2026-1042 |
| Invoice reference | INV-2026-1042 |
| Main lure | Updated supplier banking details |
| Requested action | Use revised payment instructions |
| Deadline | 24 hours |

The email contains **no URL and no attachment**, and it does not include any bank details. Analyst assessment: it may be a first-stage message intended to start a conversation, after which the "new" details would be supplied by reply.

---

## 3. Header and Authentication Analysis

### 3.1 Sender identity

| Header | Domain | Matches visible From? |
|---|---|---|
| From | `global-supplies.example.invalid` | — |
| Return-Path | `external-mail.example.net` | No |
| Message-ID | `external-mail.example.net` | No |
| First Received hop | `external-mail.example.net` (192.0.2.80) | No |

### 3.2 Authentication results

| Mechanism | Result | Authenticated domain | Observation |
|---|---|---|---|
| SPF | PASS | `external-mail.example.net` | Sending host authorised for its own domain |
| DKIM | PASS | `external-mail.example.net` | Valid signature from the same domain |
| DMARC | FAIL | — | Authenticated domains do not align with the visible From domain |

All results are simulated training evidence. Raw headers: [`PH_003_header.txt`](../evidence/header/PH_003_header.txt).

**Caution:** in real BEC, a message can pass DMARC (for example from a compromised genuine mailbox or a lookalike domain the attacker owns). A clean authentication result must never be treated as proof that a payment change is genuine.

---

## 4. Indicators

| # | Indicator | Strength |
|---|---|---|
| 1 | DMARC alignment failure (authenticated domain differs from visible From) | Strong |
| 2 | Unexpected change to supplier payment instructions | Strong |
| 3 | 24-hour deadline on an outstanding invoice | Moderate |
| 4 | Request to act on payment details received by email alone | Moderate |
| 5 | Message targets the finance team and invites a reply | Moderate |
| 6 | No bank details supplied (possible first-stage lure) | Moderate (analyst inference) |

Business-process analysis: [`PH_003_payment_analysis.md`](../evidence/PH_003_payment_analysis.md).

---

## 5. Verdict and Reasoning

**Verdict: SUSPECTED BEC / PAYMENT REDIRECTION FRAUD. Confidence: High (within simulated evidence).**

A technical indicator (alignment failure) and a business indicator (unexpected payment-detail change under time pressure) agree. The verdict is "suspected" because BEC is confirmed only by checking with the real supplier through a known channel.

---

## 6. MITRE ATT&CK Mapping (Indicative)

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Phishing (no link or attachment, so no sub-technique) | T1566 |
| Defense Evasion | Impersonation | T1656 |
| Impact | Financial Theft (potential) | T1657 |

Confirm IDs against the current ATT&CK release.

---

## 7. Recommended Actions (If This Were a Live Case)

| Phase | Action |
|---|---|
| Immediate | Do not change supplier details or pay against the new instructions; place any related payment on hold |
| Immediate | Contact the supplier using a **previously verified** phone number from the contract or vendor record, not from the email |
| Immediate | Escalate to the security team and preserve the original message |
| Follow-up | Search mailboxes for other messages from the same sender or domain; check whether any payment has already been made |
| If a payment was made | Contact the bank at once to request a recall, and notify management and legal |
| Prevention | Vendor change procedure with call-back verification and dual approval; awareness training for finance staff |

---

## 8. Limitations

- Evidence is simulated.
- The From domain is a reserved `.invalid` name, so no real DMARC policy was queried.
- No supplier verification was possible in the simulation.

---

## 9. Evidence Index

- Sample: [`PH_003_business_invoice_fraud.eml`](../Sample/PH_003_business_invoice_fraud.eml)
- Headers: [`PH_003_header.txt`](../evidence/header/PH_003_header.txt)
- Payment analysis: [`PH_003_payment_analysis.md`](../evidence/PH_003_payment_analysis.md)
- IOCs: [`PH_003_IOCs.md`](../evidence/PH_003_IOCs.md)
- Method: [`methodologies.md`](../evidence/methodologies.md)
