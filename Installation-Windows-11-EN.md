# Installation on Windows 11

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11) | **English**

The supported local setup runs the Python web process and worker natively on
Windows, with PostgreSQL, Redis, and Ollama in Docker Desktop Linux containers
using WSL2. This is a development and demonstration environment. A public server
requires separate [operational acceptance](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN).

## Verified Scope

Native Windows CI checks PowerShell, installation of locked dependencies,
9 configuration/runtime tests, web/worker imports, hash preservation after
checkout, and execution of the multilingual evaluator. The recorded run used
a Windows Server 2025 runner, Python 3.12.15, and Django 5.2.20. This is not
manual acceptance testing of a specific Windows 11 computer, Docker Desktop,
or GPU driver.

## 1. Prepare the Computer

You need an updated Windows 11 installation, hardware virtualization, WSL2,
Docker Desktop with **Linux containers**, Git for Windows, PowerShell 7,
Node.js 24, and uv.

When using winget, review the offered publishers and licenses:

```powershell
winget install --exact --id Git.Git
winget install --exact --id Microsoft.PowerShell
winget install --exact --id OpenJS.NodeJS.LTS
winget install --exact --id astral-sh.uv
winget install --exact --id Docker.DockerDesktop
```

Open a new PowerShell 7 session after installation and start Docker Desktop:

```powershell
git --version
uv --version
node --version
npm --version
docker version
docker compose version
```

Node **24** is required. If `OpenJS.NodeJS.LTS` now installs a different LTS
release, choose the official Node 24 distribution. Compose must support
`up --wait`. Available RAM must accommodate both the database and the model;
downloading the weights does not establish that inference will work.

## 2. Install from Source

```powershell
git clone https://github.com/Artem7898/ai-agents-platform.git
Set-Location ai-agents-platform
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Setup.ps1
.\.venv\Scripts\python.exe manage.py createsuperuser
```

`ExecutionPolicy Bypass` applies only to this process running the reviewed
script. It does not change the system policy. Setup:

1. Preserves an existing `.env`, or creates a new one with unique local
   passwords and ACLs for the current user.
2. Installs Python 3.12 and dependencies with `uv sync --frozen --extra dev`.
3. Installs npm dependencies and builds the interface.
4. Starts local PostgreSQL/Redis/Ollama, runs checks and migrations, and executes
   `collectstatic`.
5. Writes `deploy/windows/reports/runtime-manifest.json`.

An existing `.env` is not overwritten. If it describes another database or
environment, review the parameters **before Setup**: the migration command
will use the selected connection. Do not point the local installer at production.

`-SkipInfrastructure` and `-SkipFrontend` are intended for services/builds that
are already prepared. They do not provide replacements for skipped components.
For optional AWS/GCP SDKs, see [Configuration and Secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN).

## 3. Start Separate Processes

First terminal, from the working copy root:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Web
```

Second terminal, using the same working copy and configuration:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Worker
```

Check the configuration and the running web process:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Check
Invoke-RestMethod http://127.0.0.1:8010/ready/
```

Open `http://127.0.0.1:8010/console/` and sign in with your Django user.
The [triage screen](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN)
is at `/console/triage/` after enabling the demo and preparing the workflow.
`http://127.0.0.1:11436/v1` is the Ollama API, not an interface page; a 404 response
at its root path does not indicate a model failure.

## Version Consistency

Start compares the current Git SHA, source and `uv.lock` hashes, and Python and
Django versions with the manifest created by Setup. After changing code, the
interpreter, dependencies, or the bundle, stop **both** processes and run Setup
again. System environment variables take precedence over `.env`; do not start
the web process and worker with different overrides.

Evidence files and JSON fixtures are pinned to LF in `.gitattributes`. This
preserves fingerprints with `core.autocrlf=true`; do not manually convert
line endings in these files.

## Model and Demonstration Limitations

```powershell
docker compose --env-file .env -f deploy/windows/compose.yaml exec -T ollama ollama pull qwen2.5:3b
```

For synthetic tickets, set `DEMO_TRIAGE_ENABLED=true` in your local `.env`,
restart the web process and worker, and follow the
[Triage Guide](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN)
with endpoint `http://127.0.0.1:11436/v1`. Use the actual operator username and
the required structured-output probe. A `7b` model may not fit in available RAM.

In PowerShell, set variables as `$env:DEMO_TRIAGE_ENABLED = 'true'` and use a
backtick for line continuation. Bash `export`, `timeout`, `kill -9`, and the
`.venv/bin/python` path do not work in native Windows. Run the POSIX SIGKILL
evidence scenario on Linux/WSL2. `Stop-Process` does not establish that the Linux
crash harness has passed.

## Ports and Shutdown

| Service | Local Port |
| --- | --- |
| Web | `8010` |
| PostgreSQL | `55434` |
| Redis | `56380` |
| Ollama | `11436` |

If the web port is in use:

```powershell
Get-NetTCPConnection -LocalPort 8010 -ErrorAction SilentlyContinue
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\windows\Start.ps1 -Service Web -Port 8011
```

Ctrl+C stops the corresponding process. To stop the infrastructure:

```powershell
docker compose --env-file .env -f deploy/windows/compose.yaml stop
```

Database and model volumes are preserved. Do not use `down -v` to fix a startup
error: that command deletes data.

## Sources

- [Setup/Start and manifest](https://github.com/Artem7898/ai-agents-platform/tree/ff181cf1ea900f51a93cc7a115f04151a128d160/scripts/windows).
- [Windows Compose](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/deploy/windows/compose.yaml).
- [Windows CI](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/.github/workflows/windows.yml).
