# F-005 — Server-Side Request Forgery Through Contact Mechanic

| Field | Assessment |
|---|---|
| Finding ID | F-005 |
| Title | User-controlled `mechanic_api` URL causes backend request to an internal service |
| Affected endpoint | `POST /workshop/api/merchant/contact_mechanic` |
| OWASP API Security Top 10 | API7:2023 — Server-Side Request Forgery |
| CWE | CWE-918 — Server-Side Request Forgery (SSRF) |
| Severity | **Medium** |
| CVSS | **4.3 (CVSS v3.1 Base)** |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |
| Status | Confirmed for the internal MailHog HTTP interface |

## 1. Summary

I sent a normal authenticated Contact Mechanic request, then changed `mechanic_api` to `http://mailhog:8025/`, the internal Docker Compose address of the MailHog service. The API returned HTTP 200 and included the MailHog HTML interface in `response_from_mechanic_api`.

This demonstrates that the backend performs a server-side request to a user-selected destination and returns the destination's response to the caller.

## 2. Affected functionality

```http
POST /workshop/api/merchant/contact_mechanic
Content-Type: application/json

{
  "mechanic_code": "TRAC_JHN",
  "problem_details": "Routine maintenance check for my vehicle.",
  "vin": "[lab VIN]",
  "mechanic_api": "http://mailhog:8025/",
  "repeat_request_if_failed": false,
  "number_of_repeats": 1
}
```

The request required a valid authenticated test account. The original request capture retains its Bearer token and session cookies; keep this repository private.

## 3. Preconditions

- The requester has a valid authenticated crAPI account and can submit a Contact Mechanic request.
- The requester can influence the `mechanic_api` field.
- The target URL is reachable from the backend container.

## 4. Reproduction steps

1. Sign in using the disposable Account A lab account and open Contact Mechanic.
2. Submit a normal service request using the application's usual mechanic API URL.
3. Capture the successful normal response as the baseline.
4. Replay the request in Burp Repeater, changing `mechanic_api` to `http://mailhog:8025/`. Keep the repeat controls disabled and unchanged.
5. Send the request and inspect the `response_from_mechanic_api` value.
6. Confirm that the returned HTML identifies the MailHog interface.

## 5. Expected result

The server should not fetch arbitrary URLs selected by the client. The mechanic integration should use a fixed server-side destination or a strict allowlist of approved mechanic service endpoints. Requests to loopback, private, link-local, or other internal destinations should be blocked.

## 6. Actual result

The modified request returned HTTP 200. The JSON response included the HTML document for the MailHog interface, including the page title `MailHog`. This is evidence that the backend reached the internal service and returned its response through the Contact Mechanic API.

## 7. Security impact

An authenticated user can cause the backend to request a URL reachable from its network and receive the resulting HTTP response. Depending on network placement and permitted destinations, this class of flaw can expose internal service interfaces or data and may provide a path to further internal-service attacks.

The assessment demonstrated only the MailHog web interface HTML. It did not demonstrate access to MailHog message contents, cloud metadata, credentials, other internal services, arbitrary ports, or broader internal network compromise.

## 8. Severity rationale

The recorded CVSS v3.1 vector is `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` — **4.3 Medium**. The test required an authenticated user and demonstrated disclosure of the internal MailHog interface. It did not demonstrate integrity or availability impact.

If MailHog is treated as a separate security authority from crAPI, changing only Scope to `S:C` while retaining `AV:N/AC:L/PR:L/UI:N/C:L/I:N/A:N` produces **5.0 Medium**: the FIRST CVSS v3.1 calculator uses an Impact sub-score of 1.4363 and Exploitability sub-score of 3.1096, giving `1.08 × (1.4363 + 3.1096) = 4.9096`, which rounds up to 5.0. The primary score remains **4.3 Medium** with `S:U` because the captured test does not establish that MailHog is managed by a separate security authority. See the FIRST calculator and specification in the references.

## 9. Remediation

1. Remove the client-controlled URL where possible and select the mechanic endpoint server-side.
2. If custom destinations are a business requirement, validate against a strict allowlist of approved hosts and schemes.
3. Resolve DNS and validate all resolved IP addresses; block loopback, private, link-local, multicast, and reserved ranges for IPv4 and IPv6. Revalidate after redirects and DNS changes.
4. Disable redirects or validate each redirect destination before following it.
5. Apply outbound network controls so the workshop service cannot reach unrelated internal services.
6. Set connection, response-time, and response-size limits.
7. Add regression tests for internal destinations, alternate IP encodings, redirects, DNS rebinding, and disallowed schemes.

## 10. Evidence

![Contact Mechanic SSRF request and MailHog response](../../evidence/f-005-ssrf-contact-mechanic/screenshots/EV-05-06_internal-service-ssrf-repeater.png)


| Evidence ID | File |
|---|---|
| EV-05-01 | [EV-05-01](../../evidence/f-005-ssrf-contact-mechanic/requests-responses/EV-05-01_normal-mechanic-request.txt) |
| EV-05-02 | [EV-05-02](../../evidence/f-005-ssrf-contact-mechanic/requests-responses/EV-05-02_normal-mechanic-response.txt) |
| EV-05-03 | [EV-05-03](../../evidence/f-005-ssrf-contact-mechanic/screenshots/EV-05-03_normal-mechanic-request.png) |
| EV-05-04 | [EV-05-04](../../evidence/f-005-ssrf-contact-mechanic/requests-responses/EV-05-04_internal-service-ssrf-request.txt) |
| EV-05-05 | [EV-05-05](../../evidence/f-005-ssrf-contact-mechanic/requests-responses/EV-05-05_internal-service-ssrf-response.txt) |
| EV-05-06 | [EV-05-06](../../evidence/f-005-ssrf-contact-mechanic/screenshots/EV-05-06_internal-service-ssrf-repeater.png) |

See [`../../results/evidence-register.csv`](../../results/evidence-register.csv).

## 11. Limitations

- Only `mailhog:8025` was tested; other internal services, metadata endpoints, and broader destination ranges were not tested (T-017).
- No MailHog message body or mailbox contents were extracted.
