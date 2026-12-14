# F-001 — Broken Object Level Authorization in Vehicle-Location API

| Field | Assessment |
|---|---|
| Finding ID | F-001 |
| Title | Broken Object Level Authorization (BOLA) allows cross-account vehicle-location access |
| Affected endpoint | `GET /identity/api/v2/vehicle/{vehicleId}/location` |
| OWASP API Security Top 10 | API1:2023 — Broken Object Level Authorization |
| CWE | CWE-639 — Authorization Bypass Through User-Controlled Key |
| Severity | **Medium** |
| CVSS | **4.3 (CVSS v3.1 Base)** |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |
| Status | Confirmed for the captured Account A to Account B request |

## 1. Summary

I sent a request for Account B's vehicle using Account A's valid Bearer token. The vehicle-location endpoint returned Account B's record. The vehicle UUID in the URL belonged to Account B. The response returned HTTP 200 and included Account B's vehicle location (latitude and longitude), full name, and email address.

This demonstrates that the tested endpoint accepted an authenticated user but did not enforce ownership or an explicit authorization relationship for the requested vehicle object. The issue is consistent with Broken Object Level Authorization (BOLA).

## 2. Affected functionality

```http
GET /identity/api/v2/vehicle/{vehicleId}/location
```

Tested Account B vehicle UUID:

`dc89c29f-b4fb-42c5-96c7-398e50528757`

## 3. Preconditions

- The requester can create or use a valid low-privilege crAPI account.
- The requester knows or obtains the target vehicle UUID.
- The target vehicle belongs to another account.

## 4. Test accounts

| Account | Test identity | Observed user ID |
|---|---|---:|
| A | `apitesterA@example.com` | 8 |
| B | `apitesterB@example.com` | 9 |

Both accounts were disposable test identities created in the local crAPI instance. Passwords and active authentication material are intentionally not included in this report.

## 5. Reproduction steps

1. Authenticate as Account B and capture its own vehicle-location request.
2. Confirm the vehicle UUID in the URL and observe the normal response for Account B's vehicle.
3. Authenticate as Account A and capture Account A's dashboard request/response to establish Account A's identity context and valid token source.
4. Reuse the same vehicle UUID from Account B's request.
5. Replace the `Authorization: Bearer` value with Account A's token; keep the HTTP method, endpoint, and target vehicle UUID unchanged.
6. Send the request and compare the response with Account B's normal request.

The request transcripts and Repeater screenshot preserve the captured Authorization header and session details; this repository must remain private.

## 6. Expected result

The server should verify that the authenticated principal owns the requested vehicle or has an explicit authorization grant. If Account A has no permission to access Account B's vehicle, the API should deny access (for example, with HTTP 403) or return a non-disclosing 404 response.

## 7. Actual result

The cross-account request returned **HTTP 200**. The response body identified Account B and returned the target vehicle's location and owner information:

- `carId`: Account B's vehicle UUID
- `vehicleLocation.id`: `4`
- `vehicleLocation.latitude`: `[latitude value]`
- `vehicleLocation.longitude`: `[longitude value]`
- `fullName`: `apitesterB`
- `email`: `apitesterB@example.com`

Account B's own request to the same resource also returned HTTP 200, establishing the normal owner-access baseline. The important difference was the authenticated principal: the cross-account request used Account A's token while retaining Account B's vehicle UUID.

## 8. Security impact

An authenticated user may be able to retrieve vehicle-location data and associated identifying information for a vehicle they do not own, provided they know the vehicle identifier. In a real deployment, exposure of vehicle location can create a privacy and physical-safety concern.

The assessment did not demonstrate vehicle modification, deletion, control of a vehicle, account takeover, or access to all users' vehicles. Those impacts are not claimed.

## 9. Severity rationale

The CVSS v3.1 Base vector is:

`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` — **4.3 Medium**.

- **AV:N:** The affected API is accessed over the application's HTTP interface.
- **AC:L:** No special conditions beyond knowing the vehicle UUID were required in the test.
- **PR:L:** The requester must be authenticated with a normal user account.
- **UI:N:** No action by the victim was required during the request.
- **S:U:** The impact remains within the same application security authority.
- **C:L:** The demonstrated impact is disclosure of one vehicle's location and owner-identifying fields.
- **I:N/A:N:** No integrity or availability impact was demonstrated.

The score describes the demonstrated vulnerability characteristics. The target was a loopback-only training deployment; real deployment context and data sensitivity should be considered separately.

## 10. Remediation

1. Enforce object-level authorization on every vehicle resource operation.
2. Derive the authenticated user identity from the validated server-side security context; do not trust an identity value provided in the client request.
3. Before returning location data, verify that the requested vehicle is owned by the authenticated user or that an explicit access grant exists.
4. Apply the same authorization check consistently to read, update, delete, and related vehicle actions.
5. Add negative authorization tests: User A must not access User B's vehicle, and vice versa.
6. Log denied cross-object access attempts without logging bearer tokens or other secrets.

## 11. Evidence

![Cross-account vehicle-location response in Burp Repeater](../../evidence/f-001-vehicle-location-bola/screenshots/EV-01-07_BOLA-cross-account-repeater.png)


| Evidence ID | File |
|---|---|
| EV-01-01 | [EV-01-01](../../evidence/f-001-vehicle-location-bola/requests-responses/EV-01-01_account-A-dashboard-token-source.request.txt) |
| EV-01-02 | [EV-01-02](../../evidence/f-001-vehicle-location-bola/requests-responses/EV-01-02_account-A-dashboard-token-source.response.txt) |
| EV-01-03 | [EV-01-03](../../evidence/f-001-vehicle-location-bola/requests-responses/EV-01-03_account-B-own-vehicle-location.request.txt) |
| EV-01-04 | [EV-01-04](../../evidence/f-001-vehicle-location-bola/requests-responses/EV-01-04_account-B-own-vehicle-location.response.txt) |
| EV-01-05 | [EV-01-05](../../evidence/f-001-vehicle-location-bola/requests-responses/EV-01-05_account-A-token-requests-B-vehicle.request.txt) |
| EV-01-06 | [EV-01-06](../../evidence/f-001-vehicle-location-bola/requests-responses/EV-01-06_account-A-token-requests-B-vehicle.response.txt) |
| EV-01-07 | [EV-01-07](../../evidence/f-001-vehicle-location-bola/screenshots/EV-01-07_BOLA-cross-account-repeater.png) |

See [`../../results/evidence-register.csv`](../../results/evidence-register.csv) for the complete mapping and evidence notes.

## 12. Limitations

- Reverse-direction access (T-007) and unauthenticated access (T-019) were not tested.
- The community endpoint `/community/api/v2/community/posts/recent` is documented as a source of vehicle IDs, but that discovery path was not tested locally; only the known Account B UUID was used (T-008; see [references](../references.md)).
- Vehicle write, update, and delete operations were not tested (T-020).
