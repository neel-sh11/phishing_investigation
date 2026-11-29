# Phishing Email Investigation

A Junior SOC Analyst portfolio project that investigates **three simulated phishing emails** using header inspection, SPF/DKIM/DMARC analysis, URL breakdown, business-fraud triage and structured incident reporting.

> All emails, domains, IP addresses and invoice details are **simulated training artifacts**. No live malicious infrastructure was accessed.

---

## Cases at a Glance

| Case | Scenario | Severity | Verdict | Confidence | Report |
|---|---|---|---|---|---|
| PH-001 | Banking impersonation (credential phishing) | Medium | Phishing | High | [Report](Investigation/PH_001_report.md) |
| PH-002 | Delivery notification fraud (redelivery fee scam) | Medium | Phishing | High | [Report](Investigation/PH_002_report.md) |
| PH-003 | Business invoice fraud (BEC) | High | Suspected BEC / payment redirection | High | [Report](Investigation/PH_003_report.md) |

Confidence is "within simulated evidence". Severity and verdict criteria are defined in [`evidence/methodologies.md`](evidence/methodologies.md).

---

## Email Authentication Results

| Case | SPF | DKIM | DMARC | What it teaches |
|---|---|---|---|---|
| PH-001 | FAIL | NONE | FAIL | Every check fails and the link uses a lookalike hostname |
| PH-002 | PASS | PASS | FAIL | The sending service authenticates its own domain, but it does not align with the visible From domain |
| PH-003 | PASS | PASS | FAIL | Same pattern, used for payment redirection fraud |

**Key lesson:** an SPF or DKIM *pass* does not make an email legitimate. DMARC checks whether the authenticated domain **aligns** with the domain the reader sees.

---

## What This Project Covers

- **Header and routing analysis:** comparing From, Return-Path, Message-ID and Received hops
- **Email authentication:** evaluating SPF, DKIM, DMARC and alignment
- **URL triage:** reading hostnames correctly and spotting deceptive structure
- **BEC triage:** recognising payment-change fraud and defining verification steps
- **Indicators of Compromise (IOCs):** extracting and defanging indicators
- **SOC reporting:** verdicts, confidence levels, severity, ATT&CK mapping, recommended actions and limitations

---

## Investigation Workflow

```mermaid
flowchart LR
    A[Collect sample] --> B[Sender and headers]
    B --> C[SPF, DKIM, DMARC]
    C --> D[URL and content analysis]
    D --> E[Extract IOCs]
    E --> F[Verdict, severity, confidence]
    F --> G[Report and recommendations]
```

---

## Repository Structure

```text
phishing_investigation/
├── README.md
├── Investigation/
│   ├── PH_001_report.md
│   ├── PH_002_report.md
│   └── PH_003_report.md
├── Sample/
│   ├── PH_001_banking_impersonation.eml
│   ├── PH_002_delivery_notification.eml
│   └── PH_003_business_invoice_fraud.eml
└── evidence/
    ├── methodologies.md
    ├── PH_001_IOCs.md
    ├── PH_002_IOCs.md
    ├── PH_003_IOCs.md
    ├── PH_003_payment_analysis.md
    ├── header/
    │   ├── PH_001_header.txt
    │   ├── PH_002_header.txt
    │   └── PH_003_header.txt
    └── url_analysis/
        ├── PH_001_url_analysis.md
        └── PH_002_url_analysis.md
```

**Suggested reading order:** this README → `evidence/methodologies.md` → one case report → its supporting evidence.

---

## Safe Handling

- Samples were analysed as text only; no link was opened.
- Reserved names are used: `.invalid` and `example.*` domains, and RFC 5737 documentation IP ranges.
- URLs and IPs in analysis documents are **defanged** (for example `hxxp://` and `[.]`).
- Simulated indicators must **not** be used in real blocklists or threat intelligence feeds.

---

## Limitations

- Evidence is simulated; results do not represent real-world email traffic.
- No DNS lookups, URL reputation checks, WHOIS, sandboxing or redirect analysis were performed.
- Reserved `.invalid` domains cannot resolve, so DMARC policies could not be looked up. Authentication results are written by the analyst for training.
- PH-003 verdict would need out-of-band confirmation with the real supplier in a live case.

---

## Standards and References

- RFC 5322 — Internet Message Format
- RFC 7208 — Sender Policy Framework (SPF)
- RFC 6376 — DomainKeys Identified Mail (DKIM)
- RFC 7489 — DMARC
- RFC 5737 — IPv4 Address Blocks Reserved for Documentation
- RFC 2606 / RFC 6761 — Reserved top-level and example domain names
- MITRE ATT&CK — https://attack.mitre.org/
- NIST SP 800-61 — Computer Security Incident Handling Guide

---

## Related Project

Phishing and account compromise is risk **R01** in the companion project, [Cybersecurity Risk Assessment & GRC Case Study](https://github.com/neel-sh11/cybersecurity_risk_assessment).

---

## Version History

| Version | Summary |
|---|---|
| 1.0 | Three cases with reports, samples, headers, URL analysis and IOCs |
| 2.0 | Standard report template, severity and confidence criteria, ATT&CK mapping, recommended actions, defanged indicators, missing PH-001 IOCs added, reserved-name fixes in PH-001, parseable .eml and header files |

---

## Author

**Neelkumar Shrimali** — Cybersecurity | SOC Analysis | Information Security

- GitHub: [neel-sh11](https://github.com/neel-sh11)
- LinkedIn: Neel Shrimali
