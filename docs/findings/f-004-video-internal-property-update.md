# F-004 — Internal Video-Processing Property Is Client-Writable

| Field | Assessment |
|---|---|
| Finding ID | F-004 |
| Title | Client can update the internal video-processing `conversion_params` property |
| Affected endpoint | `PUT /identity/api/v2/user/videos/{video_id}` |
| OWASP API Security Top 10 | API3:2023 — Broken Object Property Level Authorization (property-level write control) |
| CWE | Not assigned — the captured test does not establish mass assignment of unlisted attributes |
| Severity | **Low** |
| CVSS | Not scored — only the authenticated user's own video property was changed; downstream impact not established |
| Status | Reproduced and persisted for video ID 52 owned by the authenticated test account |

## 1. Summary

I sent a PUT request to the profile-video endpoint with only `conversion_params: "-v codec h265"`. The server returned HTTP 200. A subsequent GET for the same video returned the new value, demonstrating that the update persisted. The property is an internal video-processing setting rather than ordinary profile metadata.

The test was limited to the authenticated user's own video. It did not demonstrate cross-account modification, unrestricted assignment of arbitrary model fields, command injection, or code execution.

## 2. Affected functionality

```http
PUT /identity/api/v2/user/videos/52 HTTP/1.1
Content-Type: application/json

{
  "conversion_params": "-v codec h265"
}
```

## 3. Reproduction steps

1. Sign in using the disposable account that owns profile video ID 52.
2. Capture the original GET response and note `conversion_params: "-v codec h264"`.
3. Send a PUT request to `/identity/api/v2/user/videos/52` with the JSON body shown above.
4. Observe HTTP 200 and the response containing `conversion_params: "-v codec h265"`.
5. Send a new GET request for video ID 52.
6. Confirm that the GET response still contains `conversion_params: "-v codec h265"`.

## 4. Expected result

Internal media-processing controls should not be writable by an ordinary client unless they are an explicitly intended and safely constrained user-facing feature. The server should enforce an allowlist of business-approved properties and validate all accepted values.

## 5. Actual result

The PUT request returned HTTP 200 with the modified property, and the subsequent GET response confirmed that the value persisted. Before the update, `video_name` was `sample-10s.mp4`. The PUT response changed it to `null` even though it was absent from the submitted body, and the follow-up GET still returned `null`.

## 6. Classification note

The current crAPI OpenAPI schema lists `conversion_params` as a request property for this endpoint. The evidence therefore does not establish unrestricted assignment of arbitrary unlisted fields. This report documents the narrower result: the internal conversion property was accepted from the client and persisted on the authenticated user's own video, while `video_name` was cleared even though it was omitted from the PUT body.

## 7. Security impact

An ordinary user can control an internal video-processing value for their own video. In a production application, exposing internal processing controls may allow users to influence server-side conversion behavior or interact with downstream processing in unintended ways. This assessment did not test whether the changed parameter alters conversion output, causes resource exhaustion, or enables command execution.

## 8. Severity rationale

Severity is rated **Low** because the only demonstrated change affected the authenticated user's own video, and no downstream processing exploit or cross-account integrity impact was established. A CVSS score is not assigned on the current evidence.

## 9. Remediation

1. Separate internal processing configuration from client-editable video metadata.
2. Use explicit server-side DTOs and allowlists for update operations.
3. Reject internal fields from user-controlled requests unless required by a documented feature.
4. Validate processing parameters against a strict allowlist; never concatenate untrusted values into shell commands.
5. Prefer PATCH semantics for partial updates or preserve omitted fields safely when using PUT.
6. Add regression tests proving that internal processing settings cannot be changed by ordinary users.

## 10. Evidence

![Video property update response](../../evidence/f-004-video-internal-property-update/screenshots/EV-04-08_video-property-update.png)

![Follow-up GET confirming the persisted property and cleared video_name](../../evidence/f-004-video-internal-property-update/screenshots/EV-04-09_post-update-verification.png)


| Evidence ID | File |
|---|---|
| EV-04-01 | [EV-04-01](../../evidence/f-004-video-internal-property-update/requests-responses/EV-04-01_original-video-details-request.txt) |
| EV-04-02 | [EV-04-02](../../evidence/f-004-video-internal-property-update/requests-responses/EV-04-02_original-video-details-response.txt) |
| EV-04-03 | [EV-04-03](../../evidence/f-004-video-internal-property-update/requests-responses/EV-04-03_video-property-update-request.txt) |
| EV-04-04 | [EV-04-04](../../evidence/f-004-video-internal-property-update/requests-responses/EV-04-04_video-property-update-response.txt) |
| EV-04-05 | [EV-04-05](../../evidence/f-004-video-internal-property-update/requests-responses/EV-04-05_post-update-verification-request.txt) |
| EV-04-06 | [EV-04-06](../../evidence/f-004-video-internal-property-update/requests-responses/EV-04-06_post-update-verification-response.txt) |
| EV-04-07–EV-04-09 | Original, update, and post-update verification screenshots |

See [`../../results/evidence-register.csv`](../../results/evidence-register.csv).

## 11. Limitations

- Only the authenticated user's own video was modified.
- Only `conversion_params` was submitted; no arbitrary property injection was tested.
- No other user's video was modified (T-014). The effect on conversion output or downstream security was not tested (T-024).
