# Assessment Scope

## Target

- Application: OWASP crAPI, intentionally vulnerable API training application
- Deployment: local Docker Compose environment on Windows
- Web interface: `http://127.0.0.1:8888`
- MailHog: `http://127.0.0.1:8025`
- Test identities: two disposable accounts created for this assessment

## In-scope functionality

- Authenticated account dashboard and vehicle-location APIs
- Shop order creation and order-history retrieval
- Profile-video metadata retrieval and update
- Contact Mechanic request submission
- Supporting registration, vehicle-setup, and lab-health workflows

## Out of scope

- Production systems or accounts
- Other users or datasets outside the disposable lab accounts
- Denial-of-service, destructive testing, high-volume fuzzing, or broad network scanning
- Cloud metadata services or arbitrary public targets
- Full API coverage or a complete OWASP API Security Top 10 audit

## Rules of engagement

1. Bind published ports to `127.0.0.1` and do not expose the lab to the LAN or Internet.
2. Use only disposable accounts and synthetic data created for this exercise.
3. Keep requests manual and low impact.
4. Preserve original captures separately; use masked derivatives for public release.
5. Do not expand SSRF testing to destructive targets, metadata services, or broad internal scans.
6. Stop if a request affects data outside the controlled test accounts.

The exact test boundaries and untested cases are recorded in the individual finding reports and `../results/test-register.csv`.
