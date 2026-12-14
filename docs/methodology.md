# Assessment Methodology

## Approach

I used a manual, evidence-led approach against a local OWASP crAPI training instance. I created two disposable accounts and tested selected application workflows rather than attempting exhaustive API coverage.

1. Started crAPI locally with Docker Compose and confirmed that the web interface responded on loopback.
2. Created two disposable accounts and completed the vehicle setup workflow.
3. Used the Burp Suite browser to generate authenticated traffic and reviewed it in Proxy HTTP history.
4. Replayed selected requests in Repeater, changing one test input at a time where practical.
5. Compared the authenticated account with the requested object and returned owner data for the BOLA test.
6. Compared a normal purchase quantity with a negative quantity and recorded the API response and balance display.
7. Inspected the profile-video response, changed `conversion_params`, and checked the resource again with GET.
8. Changed the Contact Mechanic destination to the internal MailHog service and reviewed the returned response.
9. Saved the original request/response captures and screenshots in the evidence directory without redacting or altering the captured files.
10. Recorded untested checks as not tested instead of treating missing evidence as a pass or failure.

## Evidence standard

A status code alone is not enough to establish a security issue. Each finding is tied to the observed behavior: an object belonging to another account, a balance change after a negative quantity, a property returned or persisted by the video API, or content returned from an internal service. Where a state change was not independently read back, the report says so.

## Reproducibility

The setup screenshot records the command `docker compose -f docker-compose.yml --compatibility up -d` followed by `docker compose ps`. It does not show a separate `docker compose pull` command. The exact crAPI commit SHA and immutable container image digests were not captured during the assessment. The lab notes list the commands needed to record these values during a future run.
