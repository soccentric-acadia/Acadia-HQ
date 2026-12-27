# Acadia HQ

[![CI](https://github.com/soccentric-acadia/Acadia-HQ/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/soccentric-acadia/Acadia-HQ/actions/workflows/ci.yml)

Cloud fleet-management app for Acadia devices — view devices remotely, manage
pairing/authorization, and run fleet operations (telemetry, faults/alarms, logs, OTA updates,
backup/restore, provisioning, factory reset, disable, location).

## Project Description

Acadia-HQ is the cloud fleet-management service for Acadia devices. Its repository is split into
an API application, an agent gateway, web assets, infrastructure configuration, database
migrations, and protocol/tooling directories. The API surface covers device management and fleet
operations: pairing and authorization, tenant-aware access, RBAC, telemetry, faults and alarms,
logs, OTA/update flows, provisioning, backup/restore, factory reset, disable operations, and
location-oriented data. The agent gateway provides the device-facing connection boundary and
frame/pairing lifecycle support. The web directory supplies the operator-facing client.

The code is evolving rather than a finished cloud product. API tests cover devices, alarms,
telemetry, pairing tokens, OIDC, RBAC, tenant isolation, and phase-specific behavior; gateway
tests cover frames, pairing, and stale-session sweeping. The web tree includes component/store
tests for faults and alarms, utilities, and authentication state. Those files show
implementation beyond the old planning label, but do not establish production deployment
readiness, complete endpoint coverage, or live device interoperability.

Use the Makefiles and `pyproject.toml` files in `api/` and `agent-gateway/` for
environment-specific commands. Migrations and infrastructure must be reviewed with the target
database and deployment environment. Authentication, tenant boundaries, destructive operations,
OTA delivery, and gateway reconnect behavior require manual verification.

## Accessing HQ from other devices (Tailscale / LAN)

`make run` picks the OIDC issuer (Keycloak) host automatically, in this order:

1. `ACADIAHQ_OIDC_ISSUER` from the environment, used verbatim;
2. the first Tailscale IPv4 (`tailscale ip -4`) — the common case for this
   deployment, which is reached over the tailnet;
3. the first `hostname -I` address (LAN-only deployments).

The issuer must be reachable from the browser on every device that opens the web UI *and* from
the API process itself, and it must be the same host for everyone: Keycloak echoes the request
Host as the token `iss`, and the API validates it against exactly this issuer. If some clients
reach HQ by a different address than the auto-detected one (e.g. LAN-only machines when the
issuer defaulted to the Tailscale IP), set it explicitly before `make run`:

```bash
ACADIAHQ_OIDC_ISSUER=http://<lan-ip>:8081/realms/acadiahq make run
```

Open the web UI on one consistent origin per device (the URL `make run` prints) — the session
cookie is per-origin, so mixing `localhost`, LAN IP, and Tailscale IP origins splits the login
session.

HQ also sits above a stateful device fleet: an apparently successful API response does not by
itself prove that a device received an operation, retained authorization, or reported the
resulting state. Review queueing, retries, stale connections, auditability, and tenant scoping
with a representative deployment. The existing tests are useful evidence for isolated contracts,
while live gateway and web workflows remain acceptance work.

## Feature Status

| # | Name / Description | Implemented? | Test Coverage? | Manual Test |
|---:|---|---|---|---|
| 1 | API application and device routes | Implemented | `api/tests/test_devices.py` | [ ] Manual verification required |
| 2 | Pairing and authorization tokens | Implemented | Pairing API and gateway tests | [ ] Manual verification required |
| 3 | OIDC authentication | Implemented | `test_oidc.py` | [ ] Manual verification required |
| 4 | RBAC enforcement | Implemented | `test_rbac.py` | [ ] Manual verification required |
| 5 | Tenant isolation | Implemented | `test_tenant_isolation.py` | [ ] Manual verification required |
| 6 | Telemetry ingestion/query | Implemented | `test_telemetry_router.py` | [ ] Manual verification required |
| 7 | Faults and alarms | Implemented | `test_alarms_router.py` | [ ] Manual verification required |
| 8 | Gateway frames and stale sweep | Implemented | Gateway frame/stale-sweep tests | [ ] Manual verification required |
| 9 | OTA, backup, provisioning, reset, disable, location | Partial: scope documented; completion varies | Partial/unknown | [ ] Manual verification required |
| 10 | Web operator client | Partial: source and focused tests exist | Web tests present | [ ] Manual verification required |
| 11 | Migrations and infrastructure deployment | Implemented | Execution unknown | [ ] Manual verification required |

## Test Evidence

Run API and gateway commands defined by their local Makefiles/`pyproject.toml`; web tests are
configured under `web/vitest.config.ts`.

## License

Dual licensed.

- **AGPL-3.0-only:** free for personal use, education, research and prototyping. You can also ship it if you publish your source as the [AGPL](../LICENSE) requires.
- **Production license:** for products that keep their source closed, contact info@soccentric.com.

Third-party code in this repository keeps its own license.
