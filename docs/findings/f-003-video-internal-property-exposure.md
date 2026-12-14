# F-003 — Internal Video-Processing Property Exposed in Profile Response

| Field | Assessment |
|---|---|
| Finding ID | F-003 |
| Title | Profile-video response exposes internal `conversion_params` property |
| Affected endpoint | `GET /identity/api/v2/user/videos/{video_id}` |
| OWASP API Security Top 10 | API3:2023 — Broken Object Property Level Authorization (excessive data exposure aspect) |
| CWE | CWE-201 — Insertion of Sensitive Information Into Sent Data (mapping is indicative) |
| Severity | **Low** |
| CVSS | Not scored — demonstrated impact is limited to the authenticated user's own video metadata |
| Status | Reproduced for video ID 52 belonging to the authenticated test account |

## 1. Summary

I queried the profile-video details endpoint for the authenticated test account's own video. The JSON response included `conversion_params: "-v codec h264"`, an internal processing parameter.

The capture demonstrates disclosure of this processing metadata to the account owner. It does not demonstrate access to another user's video or other sensitive user data.

## 2. Affected functionality

```http
GET /identity/api/v2/user/videos/52
```

Observed relevant response fields:

```json
{
  "id": 52,
  "video_name": "sample-10s.mp4",
  "conversion_params": "-v codec h264",
  "profileVideo": "data:image/jpeg;base64,[long value retained in EV-03-02]"
}
```

The full HTTP response, including the complete Base64 `profileVideo` data URL, is retained unmodified in `EV-03-02_video-details-response.txt`. The abbreviated value above is shown only to keep this report readable.

## 3. Reproduction steps

1. Sign in using the disposable account that owns profile video ID 52.
2. Open the profile page and capture the GET request for the video details.
3. Send the request to Burp Repeater or inspect the response in Proxy history.
4. Review the JSON response and identify the `conversion_params` property.

## 4. Expected result

The client-facing response should contain only properties required by the profile interface. Internal media-processing arguments should remain server-side unless the product has a documented user-facing requirement to disclose them.

## 5. Actual result

The API returned HTTP 200 and included `conversion_params: "-v codec h264"` in the video object. The captured resource belonged to the authenticated user.

## 6. Security impact

The response reveals an internal media-processing setting to an ordinary authenticated account. Such implementation details can help a user understand or target downstream processing behavior. The assessment did not demonstrate that the disclosed value enables command injection, code execution, cross-account access, or any other follow-on exploit.

## 7. Severity rationale

Severity is rated **Low** because the evidence shows disclosure of a processing parameter for the account owner's own video and no direct security consequence beyond the internal metadata exposure. A CVSS score is not assigned because the available evidence does not establish a defensible confidentiality impact against another security principal.

## 8. Remediation

1. Define a response DTO containing only client-required video properties.
2. Exclude internal processing arguments and implementation metadata from user-facing responses.
3. Keep processing configuration server-side and map internal model fields explicitly.
4. Add schema-based response tests that assert internal properties are not returned.

## 9. Evidence

![Profile-video response showing conversion_params](../../evidence/f-003-video-internal-property-exposure/screenshots/EV-03-03_video-details-burp.png)


| Evidence ID | File |
|---|---|
| EV-03-01 | [EV-03-01](../../evidence/f-003-video-internal-property-exposure/requests-responses/EV-03-01_video-details-request.txt) |
| EV-03-02 | [EV-03-02](../../evidence/f-003-video-internal-property-exposure/requests-responses/EV-03-02_video-details-response.txt) |
| EV-03-03 | [EV-03-03](../../evidence/f-003-video-internal-property-exposure/screenshots/EV-03-03_video-details-burp.png) |

See [`../../results/evidence-register.csv`](../../results/evidence-register.csv).

## 10. Limitations

- Only the authenticated user's own video was queried.
- No request for another user's video was attempted.
- The complete `profileVideo` Base64 payload is retained in the raw response capture; the report excerpt above abbreviates it for readability.
- The effect of the property on video processing or downstream security was not tested (T-024).
