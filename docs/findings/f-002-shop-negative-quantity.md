# F-002 — Negative Purchase Quantity Increases Account Credit

| Field | Assessment |
|---|---|
| Finding ID | F-002 |
| Title | Negative purchase quantity is accepted and increases available credit |
| Affected endpoint | `POST /workshop/api/shop/orders` |
| Category | Improper input validation / business-logic flaw |
| OWASP API Security Top 10 | No direct category assigned; related to business-flow integrity |
| CWE | CWE-20 — Improper Input Validation |
| Severity | **Medium** |
| CVSS | **4.3 (CVSS v3.1 Base)** |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N` |
| Status | Confirmed for the tested product and quantity `-1` |

## 1. Summary

I submitted a negative quantity to the shop order endpoint and the API accepted it. A normal purchase request using `quantity: 1` returned order ID 6 and a credit balance of `90.0`. A subsequent request using `quantity: -1` returned HTTP 200, order ID 7, and a credit balance of `100.0`. The account screenshot taken after the test also showed an available balance of $100.

This behavior demonstrates that the API did not reject a negative purchase quantity and that the returned credit balance increased after the negative-quantity request.

## 2. Affected functionality

```http
POST /workshop/api/shop/orders
Content-Type: application/json

{"product_id":2,"quantity":-1}
```

The comparison request used the same product with `quantity: 1`. Product ID 2 was shown in the saved order response as Wheel, priced at 10.00.

## 3. Preconditions

- The requester has a valid authenticated crAPI user account.
- The requester can submit a purchase request to the shop order API.
- The target product exists and is available for ordering.

## 4. Reproduction steps

1. Sign in using the disposable Account A lab account.
2. Capture a normal purchase request using product ID 2 and quantity 1.
3. Observe the HTTP 200 response with order ID 6 and credit `90.0`.
4. Replay the purchase request in Burp Repeater, changing only `quantity` from `1` to `-1`.
5. Observe the HTTP 200 response with order ID 7 and credit `100.0`.
6. Review the saved account screenshot showing the available balance after the negative-quantity test.

The request transcripts retain the captured Bearer token and session cookies; keep this repository private.

## 5. Expected result

The server should validate quantity as a positive integer within the product's allowed purchase limits. Zero, negative, non-integer, and unreasonable quantities should be rejected before any order is created or balance is changed.

## 6. Actual result

| Request | Observed response |
|---|---|
| `quantity: 1` | HTTP 200; order ID 6; credit `90.0` |
| `quantity: -1` | HTTP 200; order ID 7; credit `100.0` |

The balance displayed in the post-test screenshot was $100. The available evidence therefore demonstrates a $10 increase relative to the normal-purchase response.

## 7. Security impact

A user can submit a negative purchase quantity and cause the API to report an increased available-credit balance rather than rejecting the invalid input. In a real commerce or credit-based workflow, this type of validation failure may enable unauthorized balance manipulation or financial loss.

The assessment tested only quantity `-1`. It did not test larger negative values, cash-out, transfer, redemption, or any real payment system.

## 8. Classification note

The captured request changes the intended `quantity` field rather than adding an unrecognized model property. For that reason, this report classifies the demonstrated behavior as improper input validation and business-logic manipulation rather than classic mass assignment.

## 9. Severity rationale

The CVSS v3.1 vector is `AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N` — **4.3 Medium**. The request is made over the network by an authenticated low-privilege user; no victim interaction is needed; confidentiality and availability impacts were not demonstrated; the observed effect is a limited integrity change to the account's reported credit balance.

## 10. Remediation

1. Validate `quantity` on the server as a positive integer (`quantity >= 1`).
2. Enforce per-product maximum quantity and inventory constraints server-side.
3. Reject invalid values before persisting the order or modifying account credit.
4. Calculate totals and balance changes using trusted server-side product prices and validated quantities.
5. Use decimal-safe monetary arithmetic and enforce an invariant that a purchase cannot increase credit.
6. Add regression tests for `-1`, `0`, fractional values, non-numeric input, and excessive quantities.

## 11. Evidence

![Negative-quantity response showing order ID 7 and credit 100.0](../../evidence/f-002-shop-negative-quantity-business-logic/screenshots/EV-02-09_negative-quantity-repeater.png)

![Post-test account balance showing $100](../../evidence/f-002-shop-negative-quantity-business-logic/screenshots/EV-02-11_credit-after-negative-quantity-test.png)

| Evidence ID | File |
|---|---|
| EV-02-01 | [EV-02-01](../../evidence/f-002-shop-negative-quantity-business-logic/requests-responses/EV-02-01_normal-purchase-request.txt) |
| EV-02-02 | [EV-02-02](../../evidence/f-002-shop-negative-quantity-business-logic/requests-responses/EV-02-02_normal-purchase-response.txt) |
| EV-02-03 | [EV-02-03](../../evidence/f-002-shop-negative-quantity-business-logic/requests-responses/EV-02-03_negative-quantity-request.txt) |
| EV-02-04 | [EV-02-04](../../evidence/f-002-shop-negative-quantity-business-logic/requests-responses/EV-02-04_negative-quantity-response.txt) |
| EV-02-05–EV-02-06 | Normal purchase order-history request/response |
| EV-02-07–EV-02-12 | Burp and balance screenshots showing baseline, normal purchase, negative-quantity response, and post-test balance |

See [`../../results/evidence-register.csv`](../../results/evidence-register.csv).

## 12. Limitations

- Only quantity `-1` was tested. The order-history response for order ID 7 was not captured (T-011).
- A larger negative quantity, zero, and a fractional quantity were not tested (T-021 to T-023).
- No payment processor or real financial account was involved.
