# Testing, Reproducibility, and Evidence

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence) | **English**

The checks distinguish contract correctness, workflow recovery, observations from a test provider, and real-model quality. A successful mock run does not establish a real email/helpdesk service's properties or a model's language understanding.

The current workflow description was checked against [`7b75451`](https://github.com/Artem7898/ai-agents-platform/commit/7b7545196d1ec2823e6872d01e84a5ecaba7010d) on 11 December 2026. Its [Linux and security CI](https://github.com/Artem7898/ai-agents-platform/actions/runs/48683185866) and [native Windows CI](https://github.com/Artem7898/ai-agents-platform/actions/runs/48683185898) reported success. The Wiki links recorded results and instructions for obtaining new ones.

## Recorded Results from the Historical Acceptance Package

The following measurements come from the package published with merge `ff181cf1ea900f51a93cc7a115f04151a128d160`. Each result applies to its source revision and test environment.

| Area | Result and Exact Revision |
| --- | --- |
| Python | 1747 passed, 0 failures/errors/skips; PostgreSQL and all enabled Chromium checks; clean `acf434ecfcc8a1184b951d585ee0b0c59918bb6d` |
| Frontend | 44 passed; production build, TypeScript, and formatting passed in the same acceptance package |
| Static checks | Ruff, Pyright with no errors/warnings, AST SQL gate, and no missing migration files |
| Wheel | Isolated installation of the base package and cloud extras; bytes of 206 source files matched the wheel |
| Runtime image | `sha256:f30814dac079aa7ec9706ff5940a2831a790800a131ab9a842fc74bbb3a006cd`; web/worker PID 1 using Django 5.2.20, DRF 3.18.2, Python 3.12.16 |
| Native Windows | 9 configuration/runtime tests, PowerShell success/failure controls, web/worker imports; `266e042eb11c0833ab007f571fc6097f2db28199` also verified artifact hashes and the evaluator CLI after checkout |
| Windows source files | `.gitattributes` preserves LF for hash-sensitive evidence and evaluation JSON; `core.autocrlf=true` verified |

The Python run contains 223 WhiteNoise warnings about missing test `STATIC_ROOT`; functional/browser/asset checks passed. The native runner was Windows Server 2025, rather than a manual Windows 11 acceptance test with Docker Desktop.

The package's [verification.json](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/evidence/security-roadmap/verification.json) records versions, duration, and scope. [Windows CI](https://github.com/Artem7898/ai-agents-platform/actions/runs/48218944161) and [Linux/security CI](https://github.com/Artem7898/ai-agents-platform/actions/runs/48218944167) cover the subsequent Windows fix. A new run will produce different UUIDs, timestamps, and hashes.

## Verification Levels

| Level | What It Checks | What It Does Not Establish |
| --- | --- | --- |
| Unit | Schemas, invariants, limits, parsers, and verifier | PostgreSQL locking or a real service |
| Integration + PostgreSQL | Transactions, deduplication, concurrency, lease/fencing, permissions, migrations | The behavior of an untested vendor API |
| Chromium | Login, forms, navigation, decisions/conflicts, and mobile viewport | Real-model results |
| Process-kill harness | A real SIGKILL of its own worker, lease expiry, and recovery | Every crash/network/provider failure mode |
| Provider-side receiver | Requests/receipts outside the application's PostgreSQL and a duplicate-delivery negative control | Actual email delivery |
| Model evaluation | Metrics for supplied predictions/labels and provenance | The truth of self-declared digests/labels or quality beyond the sample |

## Repeat Functional Checks

Use a checkout of the selected SHA, Python 3.12+, Node.js 24, and a separate PostgreSQL instance. `DATABASE_URL` must point to a test database; the pytest role needs privileges to create an isolated test database. Do not point tests at production.

```bash
uv sync --frozen --all-extras
npm --prefix frontend ci
npm --prefix frontend test
npm --prefix frontend run format:check
npm --prefix frontend run build
npm --prefix frontend exec -- playwright install --with-deps chromium
uv run --frozen --all-extras ruff check .
uv run --frozen --all-extras python scripts/audit_sql.py src config
uv run --frozen --all-extras pyright
DJANGO_SETTINGS_MODULE=config.settings.test \
  uv run --frozen --all-extras python manage.py makemigrations --check --dry-run
```

For a full Linux run with browser checks and a fresh report directory:

```bash
mkdir -p demo-evidence
DJANGO_SETTINGS_MODULE=config.settings.test CONSOLE_BROWSER_TESTS=1 \
  uv run --frozen --all-extras pytest \
  --basetemp=demo-evidence/pytest --junitxml=demo-evidence/pytest-results.xml
uv build --wheel
uv run --frozen --all-extras python scripts/wheel_smoke.py
```

Pytest clears `--basetemp`; use a directory dedicated to this purpose. Freeze the source first: the proof compares the Git SHA, tracked patch, and permitted untracked source before and after execution. Changing files during collection invalidates the result. The Docker runtime does not contain Git; run Git/proof commands from the host checkout.

## V1 Triage Crash Proof

The scenario requires PostgreSQL, `OUTBOX_LEASE_SECONDS=15`, a V1 scenario, and an isolated database without a competing general-purpose worker. On Linux/WSL, the supervisor:

1. Obtains a recommendation and records a scripted human decision.
2. Waits for the sink receipt to commit while the sink holds the HTTP response.
3. Confirms that the save checkpoint is unfinished and SIGKILLs only its own worker.
4. Reads the actual lease, waits for expiry, and starts a replacement for the same `run_id`.
5. Verifies the second attempt of the same command, the original receipt, and one destination row.

Database statuses/leases are not edited manually. A separate negative V1 case has zero destination rows. Using the base demo configuration from the [triage guide](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN), create a separate V1 scenario. The proof starts its own temporary HTTP sink; an existing V2 file is not suitable:

```bash
set -euo pipefail
read -r -p 'Existing active owner username: ' PROOF_OPERATOR
mkdir -p deploy/triage/reports
PROOF_SESSION="$(mktemp -d deploy/triage/reports/proof-XXXXXX)"
uv run --frozen python manage.py triage_demo seed \
  --operator "$PROOF_OPERATOR" --base-url http://127.0.0.1:11435/v1 \
  --model qwen2.5:3b --schema-version 1 --output "$PROOF_SESSION/seed"
uv run --frozen python manage.py triage_demo proof \
  --operator "$PROOF_OPERATOR" --scenario "$PROOF_SESSION/seed/scenario.json" \
  --output "$PROOF_SESSION/proof"
```

Run the second step only after a successful seed. `--mock-provider` explicitly identifies an Ollama protocol fixture; scripted decisions are not actual operator review. The legacy proof command does not test V2.

## Independent Receiver for External Effects

Five recovery scenarios use an HTTP receiver backed by SQLite outside the application's PostgreSQL: accepted → crash → reconcile; delayed empty/unknown observations; authoritative non-acceptance followed by a checked retry; and a negative control that actually observes two effects.

For a fresh evidence package, choose a new absolute path, then run:

```bash
read -r -p 'New absolute evidence directory: ' EFFECTS_PROOF_DIR
DJANGO_SETTINGS_MODULE=config.settings.test \
  uv run --frozen --all-extras python manage.py prove_effects_recovery \
  --output "$EFFECTS_PROOF_DIR" --timeout 180
python scripts/verify_effects_evidence.py "$EFFECTS_PROOF_DIR"
```

The verifier uses the standard library without Django, a database, or network access. It validates bounded regular files/paths, hashes, case/JUnit totals, identities, lists of actual requests/receipts, transition history, SIGKILL/lease/restart, and the worker-log hash. A consistent manifest is insufficient if the observations contradict it.

If the manifest digest comes from a separate trusted channel, pin it:

```bash
read -r -p 'Trusted manifest SHA-256: ' EFFECTS_MANIFEST_SHA256
python scripts/verify_effects_evidence.py "$EFFECTS_PROOF_DIR" \
  --expected-manifest-sha256 "$EFFECTS_MANIFEST_SHA256"
```

Receiver independence means that observations have a separate store. The test operator still creates the unsigned package; hashes do not establish that person's identity or provide external attestation.

## Verify Published Hashes

Run this command from the checkout; it does not start the application:

```bash
python - <<'PY'
import hashlib, json
from pathlib import Path
root = Path('docs/evidence/security-roadmap')
for name, expected in json.loads((root / 'checksums.json').read_text()).items():
    assert hashlib.sha256((root / name).read_bytes()).hexdigest() == expected, name
print('Artifact hashes match')
PY
```

Preserve the original bytes and LF endings. Investigate a mismatch rather than regenerating the manifest merely to obtain a passing result.

## Current Dependency and Image Checks

The [CI workflow](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/.github/workflows/ci.yml) runs on push, pull request, weekly schedule, and manual dispatch. It separates functional tests from three security jobs. The artifacts identify the run and are retained for seven days.

| CI job | Scope | Report or gate |
| --- | --- | --- |
| `security-dependencies` | Python registry pins from the lockfile, including extras and platforms, plus the npm lockfile | Reports dependency coverage. Any known Python advisory and HIGH/CRITICAL npm advisories fail the gate |
| `security-secrets` | Heuristic Trivy scan of the checked-out tree | Reports file, line, rule and severity without matched values |
| `security-image` | One freshly built image for web and worker. Smoke tests and Trivy 0.77.0 assess the resulting image | Publishes `image-audit.json` with every severity and the full inventory, `image-sbom.cdx.json` in CycloneDX format, and `runtime.json`. A separate gate fails on HIGH/CRITICAL, including unfixed advisories, or an invalid or incomplete report |

The image smoke verifies startup failure without required production configuration, local development startup, native SDK imports, and the API → PostgreSQL outbox → worker path with an idempotent retry. The image excludes `pip`, `ensurepip`, `uv`, and Git. The current scan applies to its exact image ID and advisory database. See the [dependency and image guide](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/security-dependency-checks.md) and [security remediation PR](https://github.com/Artem7898/ai-agents-platform/pull/24).

Git-pinned `django-nova` and local code are outside PyPI advisory coverage. The secrets job scans the current tree. Review Git history and deployment secret stores separately where required. Send suspected vulnerabilities privately under the [security policy](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/SECURITY.md).

### Historical scan measurements

Recorded results: `pip-audit` 2.10.1 covered 101 registry pins with 0 advisories; npm and the source secret scan reported 0 findings. The Git version of `django-nova` and local code are outside PyPI advisory coverage and require review. The secret scan applies heuristic rules to the current tree, rather than the entire Git history.

The runtime in that package passed Trivy 0.77.0 with 0 HIGH / 0 CRITICAL findings, including unfixed issues in the recorded database. The Trivy DB SHA-256 was `eff2b3060cad82e7d5574d7567c9eb7e7ad84b3071c736a2be91e2b20b71665f`. Build and donor images were outside that runtime gate. The runtime retains the APK inventory of copied native libraries. The Python CRC32C fallback passed its correctness check on Alpine. Performance was outside that check.

The [historical acceptance package](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/evidence/security-roadmap/README.md) contains its inventory and results.

## What Still Requires External Acceptance

A real helpdesk/email service, the quality of particular model weights, a customer dataset, operator time savings, TLS/MFA, Redis connectivity, encryption, and backup restore/RPO/RTO are not established by this package. See [implementation boundaries](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN) and [operations](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN) for next steps.
