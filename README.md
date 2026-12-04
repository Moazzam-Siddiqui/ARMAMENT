# ARMAMENT

**Approval-gated incident response for Dockerized services.**

ARMAMENT helps small engineering teams investigate Docker service incidents without handing an AI agent unrestricted authority. It gathers service health, logs, restart history, and resource evidence; explains what it finds; and can propose bounded remediation. Restart, memory-limit changes, and image rollback remain behind a human approval step in the TrueForge harness.

> **Current release: self-hosted developer preview.** ARMAMENT is not yet a production-certified or standalone SRE platform. The first commercial engagement is a scoped, assisted pilot for one trusted team and one dedicated Docker host. Production use is gated on the checks in [Commercial readiness](docs/COMMERCIAL_READINESS.md).

## Who it is for

Small platform and engineering teams running Docker Compose workloads on a dedicated Linux host or Windows machine with Docker Desktop. The initial deployment is deliberately narrow: one operator/team, explicitly opted-in containers, and human approval for every state-changing action.

## What it does

- Discovers only containers carrying the configured management label (default: `sentinel.managed=true`).
- Reads service health, logs, restart history, and resource statistics.
- Gives an AI agent structured tools to investigate and explain service conditions.
- Offers bounded restart, memory-limit increase, and image rollback operations.
- Marks state-changing tools as destructive so the TrueForge harness can require human approval.
- Records state-changing attempts in a persistent, size-bounded JSONL audit log.

## First commercial offer: assisted pilot

The initial offer is a paid, scoped deployment—not an unattended production automation subscription.

A pilot covers one customer team, one dedicated Docker host, an agreed set of labelled services, configuration and onboarding, a disposable-workload acceptance test, operator handover, and a written findings report. Scope, support window, price, and production-use approval are agreed in writing before work begins.

See [Pilot offer](docs/PILOT_OFFER.md) and [Go-to-market plan](docs/GO_TO_MARKET.md).

## Quick start (developer preview)

Requirements: Docker Engine/Desktop with Compose v2, Python 3.11+, a Groq API key, and a separate TrueForge installation. Daytona is optional.

```bash
git clone https://github.com/Moazzam-Siddiqui/ARMAMENT
cd ARMAMENT
python scripts/bootstrap.py
```

The bootstrap creates a virtual environment, installs the Python package, prompts for credentials without echoing them, generates a random MCP bearer token, creates a private `.env` without overwriting an existing one, builds the containers, and waits for local health endpoints.

Then install/start TrueForge separately and provision the agent using the created environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\python.exe scripts/provision.py
```

```bash
# macOS/Linux
.venv/bin/python scripts/provision.py
```

Open http://localhost:8791 and start a session with the sentinel agent. The read-only ARMAMENT operations dashboard is at http://localhost:8931/dashboard. Enter the `SENTINEL_AUTH_TOKEN` from your private `.env` to view managed services and recent remediation audit events. Approvals and remediation actions remain in the TrueForge UI.

Follow [setup](docs/setup.md), [architecture](docs/architecture.md), [tools](docs/tools.md), and [troubleshooting](docs/troubleshooting.md).

## Safety boundaries

- Only containers with the configured management label can be listed or resolved by name/ID. Label only workloads you explicitly authorize.
- The Docker socket is effectively root-equivalent access to the host. Run on a dedicated trusted machine and protect the Docker daemon.
- Restrict ports 8931 and 8932 to the harness and trusted operators with host firewall/network controls. Never port-forward them or expose them directly to the public internet.
- The MCP endpoint requires a generated bearer token. The Groq shim separately requires the provider's bearer credential and enforces a 2 MiB request-body limit plus a 16-request concurrency ceiling.
- Keep `.env` private. It is used by the provisioning script and is gitignored.
- Verify the TrueForge approval prompts with disposable workloads before enabling remediation.
- The audit log rotates at 10 MiB with five backups. It is local operational evidence, not tamper-proof or a substitute for centralized audit storage.
- No independent security audit or production end-to-end validation is claimed.

## Operations

```bash
docker compose ps
docker compose logs -f
docker compose restart
docker compose down
```

The named `armament-audit` volume survives container recreation. Back it up according to your retention policy.

## Development

```bash
python -m pip install -e ".[dev]"
python -m compileall -q sentinel_ops scripts tests
python -m pytest -q
ruff check .
```

## Commercial readiness

Before charging for production use, complete every applicable release gate in [docs/COMMERCIAL_READINESS.md](docs/COMMERCIAL_READINESS.md). A paid pilot is a limited implementation engagement and must not be represented as production certification.

## License

MIT. See [LICENSE](LICENSE). The current license permits commercial use; it does not provide a proprietary licensing model or create paid support obligations.
