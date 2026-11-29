# PH-003 — Payment Redirection Analysis

## 1. Case Information

| Field | Details |
|---|---|
| Case ID | PH-003 |
| Scenario | Business invoice fraud (BEC) |
| Analysis type | Payment instruction fraud |
| Evidence type | Simulated |

---

## 2. Email References

| Item | Details |
|---|---|
| Invoice number | INV-2026-1042 |
| Claimed sender | Global Supplies, Accounts Department |
| Requested action | Use updated payment instructions |
| Deadline | 24 hours |

---

## 3. URL and Attachment Analysis

| Item | Result |
|---|---|
| URL present | No |
| Attachment present | No |
| URL reputation check | Not applicable |
| Attachment analysis | Not applicable |

Detection in this case therefore depends on header analysis and business-process checks, not on malicious content.

---

## 4. Payment-Change Verification Checklist

| Check | Question | Result in this case |
|---|---|---|
| Expected? | Was a banking change announced earlier through a trusted channel? | No evidence of any prior notice |
| Channel | Did the request arrive only by email? | Yes |
| Sender identity | Does the authenticated domain align with the visible sender? | No (DMARC alignment failure) |
| Urgency | Is there pressure to act quickly? | Yes (24 hours) |
| Details supplied | Are the new bank details included? | No (possible first-stage lure) |
| Call-back | Has the supplier confirmed by a known phone number? | Not performed (simulation) |
| Approval | Has the change gone through the vendor change procedure? | Not performed (simulation) |

---

## 5. Business Risk

If acted on, the organisation could send a legitimate invoice payment to an attacker-controlled account, causing direct financial loss that is often hard to recover.

---

## 6. Recommended Verification and Controls

**Before any payment:**

1. Do not change supplier bank details based solely on an email.
2. Contact the supplier using a previously verified phone number (contract or vendor record).
3. Confirm the change with an authorised representative of the supplier.
4. Follow the organisation's dual-approval payment process.
5. Escalate suspicious requests to the security team.

**Preventive controls:**

- A formal vendor master-data change procedure with call-back verification
- Dual approval for new or changed payee details
- A waiting period before first payment to changed details
- Awareness training for finance staff on BEC
- Email gateway rules to flag external senders and DMARC failures

---

## 7. Assessment

**Suspicious payment-redirection attempt.** Further verification of the supplier's identity is required before any action.

All evidence is simulated.
