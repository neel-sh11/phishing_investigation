# Investigation Methodology

This document describes the procedures, criteria and conventions used across all phishing investigations in this repository.

---

## 1. Investigation Process

| Step | Action | Output |
|---|---|---|
| 1 | Collect the suspicious email sample and assign a case ID | `Sample/` file |
| 2 | Examine sender information | Sender identity table |
| 3 | Analyse email headers (From, Return-Path, Message-ID, Received) | `evidence/header/` file |
| 4 | Evaluate SPF, DKIM and DMARC | Authentication table |
| 5 | Identify suspicious URLs and attachments | `evidence/url_analysis/` file |
| 6 | Extract Indicators of Compromise | `evidence/*_IOCs.md` |
| 7 | Determine verdict, confidence and severity | Case report |
| 8 | Document findings, limitations and recommended actions | `Investigation/` report |

---

## 2. Email Authentication Quick Reference

| Mechanism | What it checks | Domain examined |
|---|---|---|
| SPF | Whether the sending server is authorised for the envelope sender domain | Return-Path (`smtp.mailfrom`) |
| DKIM | Whether a valid cryptographic signature covers the message | Signing domain (`header.d`) |
| DMARC | Whether SPF or DKIM passed **and aligned** with the visible From domain | Visible From (`header.from`) |

**Alignment** means the authenticated domain matches the From domain the reader sees. A message can pass SPF and DKIM and still fail DMARC if those domains belong to someone else.

An authentication **pass** is not proof of legitimacy: attackers can authenticate domains they control or send from compromised genuine accounts.

---

## 3. Indicator Strength

| Strength | Meaning | Examples |
|---|---|---|
| Strong | Hard to explain innocently; carries most of the verdict | DMARC failure with a mismatched sender, lookalike link, unexpected payment-detail change |
| Moderate | Suspicious in context; supports a strong indicator | Urgency, differing Return-Path, request through a link |
| Weak | Common in legitimate mail; not meaningful alone | Generic greeting, HTTPS link |

---

## 4. Verdict Categories

| Verdict | Use when |
|---|---|
| Phishing | Evidence shows the message impersonates a trusted party to obtain credentials, data or money |
| Suspected BEC / payment redirection fraud | A business-payment lure is likely, but confirmation requires out-of-band verification |
| Suspicious: inconclusive | Indicators conflict or evidence is insufficient |
| Spam | Unsolicited bulk mail without deceptive impersonation |
| Legitimate | Evidence supports a genuine message |

---

## 5. Confidence Levels

| Level | Meaning |
|---|---|
| High | At least two independent strong indicators agree |
| Medium | One strong indicator plus supporting moderate indicators |
| Low | Mostly moderate or weak indicators |

In this repository confidence is always stated **within simulated evidence**.

---

## 6. Severity Levels

| Severity | Criteria |
|---|---|
| Critical | Evidence of successful compromise with significant impact (credentials used, funds transferred) |
| High | Likely to cause serious harm if acted on, for example payment redirection or executive impersonation; no confirmed compromise |
| Medium | Credential or payment lure aimed at individuals; no user interaction recorded |
| Low | Low-sophistication or generic unwanted mail with minimal potential harm |

Severity can rise if the user interacted with the message.

---

## 7. Evidence Handling and Safety

- Preserve original samples unchanged.
- Analyse samples as text only; never open links or attachments from live malicious mail on a normal workstation.
- **Defang** URLs, IP addresses and email addresses in analysis documents (`hxxp://`, `[.]`, `[@]`).
- Record findings accurately and distinguish **observations** from **inferences**.
- Document limitations in every report.
- Never use simulated indicators in real blocklists.

Raw artifacts in `Sample/` and `evidence/header/` stay in their original form so they can be parsed.

---

## 8. Simulation Conventions

- Domains use reserved names: `.invalid`, `example.com`, `example.net` and their subdomains, and the `.example` top-level label.
- IP addresses use RFC 5737 documentation ranges.
- Authentication results are written by the analyst for training purposes. Reserved domains cannot resolve, so no real SPF, DKIM or DMARC lookup took place.

---

## 9. Report Template

Every case report follows the same structure:

1. Case summary (severity, verdict, confidence)
2. Email overview
3. Header and authentication analysis
4. Indicators with strength ratings
5. Verdict and reasoning
6. MITRE ATT&CK mapping (indicative)
7. Recommended actions
8. Limitations
9. Evidence index

---

## 10. References

- RFC 5322 — Internet Message Format
- RFC 7208 — Sender Policy Framework (SPF)
- RFC 6376 — DomainKeys Identified Mail (DKIM)
- RFC 7489 — Domain-based Message Authentication, Reporting and Conformance (DMARC)
- RFC 5737 — IPv4 Address Blocks Reserved for Documentation
- RFC 2606 and RFC 6761 — Reserved top-level and special-use domain names
- MITRE ATT&CK — https://attack.mitre.org/
- NIST SP 800-61 — Computer Security Incident Handling Guide
