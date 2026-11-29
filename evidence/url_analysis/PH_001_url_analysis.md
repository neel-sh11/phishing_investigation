# PH-001 — URL Analysis

## 1. Suspicious URL (Defanged)

```text
hxxp://securebank[.]example[.]com[.]verify-account[.]invalid/login
```

The URL is defanged so it cannot be clicked by accident. The raw form is only in the sample email.

---

## 2. URL Breakdown

| Component | Value |
|---|---|
| Scheme | `http` (unencrypted) |
| Full hostname | `securebank.example.com.verify-account.invalid` |
| Top-level label | `.invalid` |
| Registrable domain (read right to left) | `verify-account.invalid` |
| Subdomain labels | `securebank.example.com` |
| Path | `/login` |
| Query string | None |

---

## 3. How to Read the Hostname

A hostname is read **from right to left**. The owner of a site is the registrable domain at the right-hand end, here `verify-account.invalid`. The text `securebank.example.com` at the left is only a set of subdomain labels that the attacker chose, designed to look like the bank at a quick glance.

---

## 4. Observations

1. The URL uses unencrypted HTTP for a login page.
2. The hostname begins with a banking-style name.
3. The real registrable domain, `verify-account.invalid`, is unrelated to the claimed bank.
4. The structure is a deceptive "lookalike subdomain" pattern.
5. The `/login` path matches the email's request to verify account information.

---

## 5. Security Assessment

The URL shows deliberate domain deception. In this simulation the `.invalid` name is a reserved placeholder that cannot be registered or resolved (RFC 2606 / RFC 6761). A real attacker would use a registrable domain, so the same structural pattern would apply.

---

## 6. Limitations and Next Steps in a Live Case

Not performed here:

- Live website access
- DNS resolution
- Redirect chain analysis
- External reputation checks

A live case would add: URL reputation lookups, domain registration age (WHOIS), TLS certificate details, and a screenshot taken in an isolated sandbox.

---

## 7. Preliminary URL Verdict

**Suspicious: deceptive hostname on a login path.** Simulated training evidence.
