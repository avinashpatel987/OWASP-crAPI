# API Security Assessment Report — OWASP crAPI

**Assessment period:** 13–14 December 2026  
**Application:** OWASP crAPI — local intentionally vulnerable training environment  
**Web entry point:** `http://127.0.0.1:8888`  
**MailHog:** `http://127.0.0.1:8025`  
**Tools:** Docker Compose, Burp Suite Professional, Chromium-based browser, manual HTTP request/response review

## 1. Executive summary

I carried out a focused manual API security assessment against a locally deployed OWASP crAPI instance. I created two disposable accounts to establish authenticated baselines and test cross-account object authorization. I also tested the shop purchase flow, a profile-video resource, and the Contact Mechanic feature.

Five security-relevant behaviors were reproduced and documented. The strongest demonstrated impacts were: (1) access to another account's vehicle location using a valid account token and a known vehicle UUID; (2) an increase in account credit after submitting a negative purchase quantity; and (3) retrieval of an internal Docker service's HTML response through a user-controlled URL parameter. Two lower-severity observations concern exposure and modification of an internal video-processing property on the authenticated user's own video.

The findings are limited to the behavior shown in the captured tests.

## 2. Findings overview

| ID | Finding | Severity | CVSS v3.1 | Result |
|---|---|---:|---:|---|
| F-001 | BOLA in vehicle-location API | Medium | 4.3 | Cross-account vehicle-location response reproduced |
| F-002 | Negative purchase quantity increases account credit | Medium | 4.3 | Quantity `-1` accepted; response and post-test balance showed 100.0 |
| F-003 | Internal video-processing property exposed in profile response | Low | Not scored | Reproduced for the authenticated user's own video |
| F-004 | Internal video-processing property is client-writable | Low | Not scored | Update accepted and persisted for the authenticated user's own video |
| F-005 | SSRF through Contact Mechanic URL parameter | Medium | 4.3 | Confirmed response from internal MailHog service |

F-003 and F-004 are qualitative Low observations and are not assigned numeric CVSS scores.

## 3. Scope and environment

The target was the local crAPI web application exposed on loopback at `127.0.0.1:8888`. MailHog was available in the Docker Compose network and exposed locally at `127.0.0.1:8025`. The deployment was performed on Windows from an archive of the official OWASP crAPI `main` branch. The `LISTEN_IP` environment variable was set to `127.0.0.1` before startup. The saved terminal capture does not show a Compose version, source commit SHA, or immutable image digests.

Two disposable local test accounts were used:

| Account | Test identity | Observed user ID |
|---|---|---:|
| A | `apitesterA@example.com` | 8 |
| B | `apitesterB@example.com` | 9 |

The tested functionality covered dashboard and vehicle-location requests, shop order creation and order history, profile-video retrieval and update, and Contact Mechanic submission. Full endpoint coverage was not attempted. See [`assessment-scope.md`](assessment-scope.md) and [`../results/api-inventory.csv`](../results/api-inventory.csv).

## 4. Methodology

The assessment was manual and evidence-led:

1. Deploy crAPI locally and verify that the web interface returns an HTTP response on loopback.
2. Create two disposable accounts and complete their vehicle setup workflow.
3. Capture authenticated requests and responses using Burp Suite Proxy HTTP history.
4. Establish identity and owner-access baselines for both accounts.
5. Modify selected request parameters in Burp Repeater while holding other request elements constant.
6. Compare the observed response, account credit, and persisted video property before and after the test.
7. Save the original request/response transcripts and screenshots in the evidence directory without redacting or altering the captured files.
8. Record unperformed validations as limitations rather than assuming a successful or failed result.

The workflow used OWASP crAPI as a training target. Finding classifications are based on the behavior shown in the saved requests and responses.

## 5. API inventory summary

| Method | Endpoint | Observed behavior | Assessment note |
|---|---|---|---|
| GET | `/identity/api/v2/user/dashboard` | HTTP 200 for Accounts A and B | Identity baseline only |
| GET | `/identity/api/v2/vehicle/{vehicleId}/location` | HTTP 200 for B's own vehicle and when A's token requested B's vehicle | F-001 |
| POST | `/workshop/api/shop/orders` | Quantity `1` returned credit `90.0`; quantity `-1` returned credit `100.0` | F-002 |
| GET | `/workshop/api/shop/orders/all?limit=30&offset=0` | HTTP 200; response showed normal order ID 6 | Supporting shop workflow evidence |
| GET | `/identity/api/v2/user/videos/{video_id}` | Response included `conversion_params` and a Base64 `profileVideo` data URI | F-003 |
| PUT | `/identity/api/v2/user/videos/{video_id}` | Accepted `conversion_params: "-v codec h265"`; subsequent GET showed the value persisted | F-004 |
| POST | `/workshop/api/merchant/contact_mechanic` | User-controlled `mechanic_api` returned the MailHog HTML page when set to `http://mailhog:8025/` | F-005 |
| GET | `/verify-vehicle` | HTTP 200 with the frontend HTML application shell | Supporting UI capture, not the backend vehicle-registration API |

## 6. Severity calibration

F-003 and F-004 are rated Low because testing showed exposure and modification only on the authenticated user's own video, with no demonstrated cross-account or downstream impact.

## 7. Finding summaries

### F-001 — Broken Object Level Authorization in vehicle-location API

Account B's vehicle-location request established the normal owner-access baseline. The same vehicle UUID was then requested using Account A's valid token. The API returned HTTP 200 and Account B's coordinates and owner-identifying fields.

**Impact demonstrated:** disclosure of another account's vehicle location and identifying information to an authenticated user.

**Severity:** Medium, CVSS v3.1 4.3. See [`findings/f-001-vehicle-location-bola.md`](findings/f-001-vehicle-location-bola.md).

### F-002 — Negative purchase quantity increases account credit

A normal purchase request with `quantity: 1` returned order ID 6 and credit `90.0`. A subsequent request using `quantity: -1` returned HTTP 200, order ID 7, and credit `100.0`. A saved post-test account screenshot also showed an available balance of $100.

**Impact demonstrated:** the negative quantity was accepted, and the response reported an increase from the normal-purchase balance of $90 to $100.

**Classification:** improper quantity validation / business-logic flaw. The request changed the intended `quantity` field; this is reported as input validation and business-flow integrity, not as classic mass assignment.

**Severity:** Medium, CVSS v3.1 4.3. See [`findings/f-002-shop-negative-quantity.md`](findings/f-002-shop-negative-quantity.md).

### F-003 — Internal video-processing property exposed in profile response

The authenticated user's profile-video endpoint returned the `conversion_params` property with the value `-v codec h264`. The response included an internal video-processing property.

**Impact demonstrated:** an ordinary authenticated user can see an internal video-processing parameter in their own profile-video response.

**Severity:** Low (qualitative; no CVSS score assigned). See [`findings/f-003-video-internal-property-exposure.md`](findings/f-003-video-internal-property-exposure.md).

### F-004 — Internal video-processing property is client-writable

I sent a PUT request to `/identity/api/v2/user/videos/52` with only `{"conversion_params":"-v codec h265"}`. Before the update, the original GET showed `video_name: "sample-10s.mp4"`. The PUT response returned HTTP 200, showed the new `conversion_params`, and returned `video_name: null`. A follow-up GET confirmed that `conversion_params` persisted and `video_name` remained `null`. The `video_name` field was not in the PUT body.

**Classification note:** The current OpenAPI schema lists `conversion_params` as a request property. The evidence does not establish unrestricted assignment of arbitrary unlisted attributes. It shows that this processing property was accepted and persisted, while `video_name` was cleared despite being omitted from the request body.

**Severity:** Low (qualitative; no CVSS score assigned). See [`findings/f-004-video-internal-property-update.md`](findings/f-004-video-internal-property-update.md).

### F-005 — Server-Side Request Forgery through Contact Mechanic

The normal Contact Mechanic flow submitted a `mechanic_api` URL pointing to the application's mechanic endpoint. The test changed that URL to `http://mailhog:8025/`. The authenticated POST returned HTTP 200 and included the MailHog HTML interface in `response_from_mechanic_api`.

**Impact demonstrated:** the backend made a request to an internal Docker service and returned its HTTP response to the authenticated caller.

**Severity:** Medium, CVSS v3.1 4.3. See [`findings/f-005-ssrf-contact-mechanic.md`](findings/f-005-ssrf-contact-mechanic.md).

## 8. Recommendations

- Enforce object-level ownership checks for all vehicle and user-owned resources, not only the tested read operation.
- Validate purchase quantities on the server as strictly positive integers and calculate price/balance changes from trusted server-side product data. Reject negative, zero, non-integer, and out-of-range quantities.
- Return only profile-video fields required by the client; keep processing internals server-side unless a documented and justified feature requires them.
- Use explicit request DTOs and server-side allowlists for video updates; do not expose internal conversion controls to untrusted clients. Preserve existing fields safely on partial updates and validate every accepted field.
- Restrict Contact Mechanic URL selection to a server-side allowlist of approved destinations. Block loopback, private, link-local, and other internal ranges after DNS resolution; revalidate redirects; enforce egress controls and response-size/time limits.
- Add regression tests for cross-account access, invalid purchase quantities, property exposure/write boundaries, and SSRF destination validation.
- Log security-relevant denials and validation failures without recording tokens, cookies, or other secrets.

## 9. Evidence and integrity

The repository contains the original request/response captures and screenshots without redaction. These files include authentication tokens, session cookies, vehicle verification PINs, and other lab data; keep the repository private and do not publish it publicly. The evidence register maps each capture to its test and finding.

## 10. Assessment boundary

This was a focused assessment of selected local API workflows, not a complete API inventory or full OWASP API Security Top 10 audit. The assessment results apply only to the local training deployment and captured requests. Test coverage is recorded in the test register.
