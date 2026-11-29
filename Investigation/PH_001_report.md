# PH-001 — Banking Impersonation

## 1. Case Summary

| Field | Details |
|---|---|
| Case ID | PH-001 |
| Scenario | Banking impersonation (credential phishing) |
| Evidence type | Simulated phishing email |
| Status | Completed |
| Severity | Medium (no user interaction recorded; would be High if credentials were submitted) |
| **Verdict** | **PHISHING** |
| **Confidence** | **High (within simulated evidence)** |

---

## 2. Email Overview

| Item | Details |
|---|---|
| Claimed sender | Secure Banking Support `<security@securebank.example.com>` |
| Recipient | `customer@example.com` |
| Date | Mon, 23 Nov 2026 10:30:00 +0530 |
| Subject | Urgent: Your Account Has Been Temporarily Restricted |
| Main lure | Account restriction warning |
| Requested action | Verify account information through a link |
| Deadline | 24 hours, with a threat of permanent suspension |

---

## 3. Header and Authentication Analysis

### 3.1 Sender identity

| Header | Domain | Matches visible From? |
|---|---|---|
| From | `securebank.example.com` | — |
| Return-Path | `mailer.example.net` | No |
| Message-ID | `mailer.example.net` | No |
| First Received hop | `mailer.example.net` (203.0.113.45) | No |

### 3.2 Authentication results

| Mechanism | Result | Observation |
|---|---|---|
| SPF | FAIL | Sender failed SPF evaluation for `mailer.example.net` |
| DKIM | NONE | No DKIM signature present |
| DMARC | FAIL | No aligned SPF or DKIM pass for the visible From domain |

All header results are simulated training evidence. Raw headers: [`PH_001_header.txt`](../evidence/header/PH_001_header.txt).

---

## 4. Indicators

| # | Indicator | Strength |
|---|---|---|
| 1 | DMARC fail with SPF fail and no DKIM | Strong |
| 2 | Link hostname imitates the bank (`securebank.example.com.verify-account.invalid`) | Strong |
| 3 | Visible From and Return-Path/Message-ID domains differ | Moderate (weak alone, since bulk senders do this legitimately) |
| 4 | Urgency and threat of permanent suspension | Moderate |
| 5 | Unencrypted `http` login link | Moderate |
| 6 | Generic greeting ("Dear Customer") | Weak |

The URL is analysed in [`PH_001_url_analysis.md`](../evidence/url_analysis/PH_001_url_analysis.md).

---

## 5. Verdict and Reasoning

**Verdict: PHISHING. Confidence: High (within simulated evidence).**

Two independent strong indicators agree: the authentication checks all fail, and the login link points to a domain unrelated to the claimed bank. Urgency, a threat and a request to "verify" account information match a standard credential-harvesting lure.

---

## 6. MITRE ATT&CK Mapping (Indicative)

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Defense Evasion | Impersonation | T1656 |

Mapping is indicative. Confirm IDs against the current ATT&CK release.

---

## 7. Recommended Actions (If This Were a Live Case)

| Phase | Action |
|---|---|
| Immediate | Do not click the link; quarantine and remove the message from mailboxes |
| Immediate | Block the sending domain and URL at the mail gateway and web proxy (live indicators only) |
| If the link was opened or credentials entered | Reset the password, revoke active sessions, enable MFA and monitor the account |
| Follow-up | Report the impersonation to the bank's abuse or fraud team |
| Prevention | User awareness on urgency lures; gateway rules for DMARC failures and lookalike domains; link scanning |

---

## 8. Limitations

- Evidence is simulated.
- No live website was accessed and no DNS resolution was performed.
- No redirect chain, certificate or external reputation check was examined.

---

## 9. Evidence Index

- Sample: [`PH_001_banking_impersonation.eml`](../Sample/PH_001_banking_impersonation.eml)
- Headers: [`PH_001_header.txt`](../evidence/header/PH_001_header.txt)
- URL analysis: [`PH_001_url_analysis.md`](../evidence/url_analysis/PH_001_url_analysis.md)
- IOCs: [`PH_001_IOCs.md`](../evidence/PH_001_IOCs.md)
- Method: [`methodologies.md`](../evidence/methodologies.md)
