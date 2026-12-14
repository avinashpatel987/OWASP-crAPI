# Local crAPI Lab

The application is not bundled in this repository. I downloaded the official OWASP crAPI `main` branch archive and deployed it locally from `crAPI-main/deploy/docker` on a Windows desktop.

## Environment

- Host: Windows desktop
- Web URL: `http://127.0.0.1:8888`
- MailHog URL: `http://127.0.0.1:8025`
- Testing tools: Burp Suite Professional and its Chromium-based browser
- Docker Compose version: not visible in the captured setup screenshot
- Exact crAPI commit SHA: not recorded
- Immutable image digests: not recorded; the captured `docker compose ps` output shows mutable `:latest` tags for several services

## Startup sequence captured

```powershell
Set-Location C:\VAPT-Projects\crapi-lab\crAPI-main\deploy\docker
$env:LISTEN_IP = "127.0.0.1"
docker compose -f docker-compose.yml --compatibility up -d
docker compose ps
curl.exe -I http://127.0.0.1:8888
```

The captured output shows ten containers started, with the web and MailHog ports mapped to `127.0.0.1`. The separate image-pull step is not shown in the saved terminal capture and is therefore not listed as part of the captured sequence. Set `LISTEN_IP` again in each new PowerShell session. Start Docker Desktop before running Compose.

## Reproducibility data to capture on a future run

The exact source commit and immutable image identifiers were not recorded for this assessment. To record them next time, use:

```powershell
# If the source is cloned with Git rather than downloaded as a ZIP:
git -C C:\VAPT-Projects\crapi-lab\crAPI-main rev-parse HEAD

# Record the Compose CLI version:
docker compose version

# Record resolved image names and IDs:
docker compose images

docker compose images --quiet | Sort-Object -Unique | ForEach-Object {
    docker image inspect $_ --format '{{.RepoTags}} {{.Id}} {{.RepoDigests}}'
}
```

A ZIP downloaded from a moving branch does not preserve a Git commit checkout. For a repeatable assessment, clone the repository, record the commit SHA, pin image digests, and save the command output before testing.

## Safety

Keep `LISTEN_IP` set to `127.0.0.1`. Do not expose this intentionally vulnerable lab to the LAN or Internet. Use only disposable test accounts and synthetic data.

## Stop the lab

```powershell
docker compose down
```
