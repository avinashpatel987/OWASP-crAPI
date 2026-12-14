# OWASP crAPI — API Security Assessment

**Author:** Avinash Patel  
**Assessment period:** 13–14 December 2026  
**Contact:** [GitHub profile](https://github.com/avinashpatel987)  
**Related project:** [OWASP Juice Shop VAPT](https://github.com/avinashpatel987/owasp-juice-shop-vapt-project)

I carried out a focused manual API security assessment against a local OWASP crAPI training deployment. I used two disposable accounts, Burp Suite, and selected application workflows to test object authorization, shop input validation, video properties, and server-side requests.

This repository contains the original assessment captures. The TXT transcripts and PNG screenshots are retained without redaction, including captured authentication tokens, session cookies, vehicle verification PINs, lab identifiers, coordinates, and response payloads. Keep this repository private; do not publish it publicly.

## Findings

| ID | Finding | Severity | CVSS v3.1 | Result |
|---|---|---:|---:|---|
| F-001 | BOLA in vehicle-location API | Medium | 4.3 | Cross-account vehicle-location access reproduced |
| F-002 | Negative purchase quantity increases account credit | Medium | 4.3 | Quantity `-1` accepted; the response reported credit increasing from 90.0 to 100.0 |
| F-003 | Internal video-processing property exposed in profile response | Low | Not scored | `conversion_params` returned for the authenticated user's own video |
| F-004 | Internal video-processing property is client-writable | Low | Not scored | `conversion_params` update accepted and persisted for the authenticated user's own video |
| F-005 | SSRF through Contact Mechanic URL parameter | Medium | 4.3 | Backend fetched and returned the internal MailHog HTML interface |

See [`docs/assessment-report.md`](docs/assessment-report.md) for the overall assessment and [`docs/findings/`](docs/findings/README.md) for the individual reports.

## Repository layout

```text
OWASP-crAPI-VAPT/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── assessment-report.md
│   ├── assessment-scope.md
│   ├── methodology.md
│   ├── references.md
│   └── findings/
│       ├── README.md
│       ├── f-001-vehicle-location-bola.md
│       ├── f-002-shop-negative-quantity.md
│       ├── f-003-video-internal-property-exposure.md
│       ├── f-004-video-internal-property-update.md
│       └── f-005-ssrf-contact-mechanic.md
├── lab/README.md
├── evidence/
│   ├── README.md
│   ├── 00-baseline/
│   └── f-001/ ... f-005/
└── results/
    ├── README.md
    ├── api-inventory.csv
    ├── evidence-register.csv
    ├── risk-register.csv
    └── test-register.csv
```

## Run the lab

The crAPI application is not included. The assessment used a local Windows deployment from the official OWASP crAPI source archive. Start Docker Desktop, then run the commands below from the deployment directory. The commands match the captured startup sequence; image pulling was not included in the captured terminal session.

```powershell
Set-Location C:\VAPT-Projects\crapi-lab\crAPI-main\deploy\docker
$env:LISTEN_IP = "127.0.0.1"
docker compose -f docker-compose.yml --compatibility up -d
docker compose ps
curl.exe -I http://127.0.0.1:8888
```

Open `http://127.0.0.1:8888` in the Burp Suite browser. MailHog is available at `http://127.0.0.1:8025`. Keep published ports bound to `127.0.0.1`; do not expose this intentionally vulnerable lab to a LAN or the public Internet. See [`lab/README.md`](lab/README.md) for the environment record and reproducibility gaps.

## Assessment boundaries

The assessment covered selected local API workflows. The test register records the checks performed and those that remain untested.

F-001, F-002, and F-005 are rated Medium; F-003 and F-004 are rated Low because the demonstrated effects were limited to the authenticated user's own video.

## Evidence handling

The TXT transcripts and PNG screenshots in this repository are the original captures and have not been redacted. They contain authentication material and other lab data; keep the repository private and do not publish it publicly. Review `git status` before every commit.

## License

The MIT License in [`LICENSE`](LICENSE) applies to project-authored documentation and supporting materials; it does not relicense the evidence captures or third-party components and assets.
