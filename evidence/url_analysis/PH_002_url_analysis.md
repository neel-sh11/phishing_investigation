# PH-002 — URL Analysis

## 1. Suspicious URL (Defanged)

```text
hxxps://parcel-redelivery[.]example[.]invalid/fee?id=PH002
```

The URL is defanged so it cannot be clicked by accident. The raw form is only in the sample email.

---

## 2. URL Breakdown

| Component | Value |
|---|---|
| Scheme | `https` |
| Hostname | `parcel-redelivery.example.invalid` |
| Top-level label | `.invalid` |
| Path | `/fee` |
| Query parameter | `id=PH002` (simulated case reference) |

In a real email, a query value like this is often a per-victim tracking token.

---

## 3. Observations

1. The URL uses HTTPS, which only means the connection is encrypted. It does not prove the site is legitimate.
2. The hostname is generic and names no delivery company or brand.
3. The link domain (`parcel-redelivery`) differs from the sender domain (`parcel-notification`).
4. The `.invalid` ending is a reserved placeholder used for the simulation.
5. The `/fee` path matches the email's request to pay a redelivery fee.
6. The query parameter identifies the simulated case.

---

## 4. Security Assessment

The URL is suspicious in the context of the email: it leads to a payment page on a domain that is unrelated to the sender and to any named carrier. Phishing sites commonly use valid HTTPS certificates, so the padlock should not be read as a trust signal.

---

## 5. Limitations and Next Steps in a Live Case

Not performed here:

- Live website access
- DNS resolution
- Redirect chain analysis
- External reputation checks

A live case would add: reputation lookups, domain registration age, TLS certificate review, and an isolated sandbox screenshot of the payment page.

---

## 6. Preliminary URL Verdict

**Suspicious: unrelated payment page behind a delivery lure.** Simulated training evidence.
