# Acadia-HQ

Fleet management application for Acadia devices (Raspberry Pi 5 and CM5).

Acadia-HQ is a web application with a Python API, a gRPC gateway for devices and a Vue front end. Operators use it to pair devices, follow their status, change settings, send commands and install updates. It runs on a Linux PC or server. Devices connect to it.

## Features

- Pairing with one-time tokens; device credentials that renew themselves
- Telemetry, health, faults, alarms and alarm rules
- Settings sent to devices, signed with an Ed25519 key
- Commands: power, services, users, SSH keys, log requests, with expiry, retry and cancel
- Update artifacts and rollouts, backup, restore and factory reset
- Users with roles, sign-in through Keycloak (OpenID Connect), separate tenants, audit log
- Gateway TLS, with optional client certificates

## Status

[infra/e2e/README.md](infra/e2e/README.md) records an end-to-end run of the API and gateway with the real device daemon of `Acadia-Configuration` on a PC: pairing, heartbeat, signed settings and several commands. No test on a physical board is recorded here.

Known gaps:

- The Compose stack in `docker/` is incomplete: it has no Keycloak and no migration or bucket step, and its web proxy does not match the API paths.
- `make e2e-enroll` expects a Rust project in `Acadia-Configuration`, which that repository no longer contains.

## Quick start

You need:

- A Linux PC with Docker and Docker Compose, usable without `sudo`
- Python 3.12 or later
- Node.js 22.18 or later in the 22 series, or 24.12 or later
- GNU Make, Git and curl

```bash
git clone https://github.com/soccentric-acadia/Acadia-HQ.git
cd Acadia-HQ
make doctor
make install
make run
make seed EMAIL=admin@example.com
```

`make run` starts the containers, applies the migrations and starts the API, gateway and web app in the background. It then prints the addresses and the development login. `make seed` links that account to a tenant; run it once.

Use the printed web address on every device. `make run` prefers the Tailscale address of the PC, if there is one, and then its LAN address. If that choice is wrong, set the sign-in address yourself:

```bash
make run ACADIAHQ_OIDC_ISSUER=http://<address>:8081/realms/acadiahq
```

## Services and ports

| Port | Service |
|---|---|
| 5173 | Web app (development server) |
| 8000 | REST API |
| 50051 | Agent gateway (gRPC) |
| 5432 | PostgreSQL |
| 9000, 9001 | MinIO (S3 storage) and its console |
| 6379 | Redis |
| 8081 | Keycloak |

All these ports are open on every network address of the PC. Use the setup only on a trusted network.

## Pairing a device

1. Create a device in the web app. HQ shows a pairing token once; it is valid for 15 minutes.
2. Enter the gateway address and the token on the device.
3. The device connects to port 50051 and sends the token. HQ returns a device ID and a credential, and stores only a hash of it.
4. The device sends heartbeats. HQ renews the credential before it ends (30 days by default).

An administrator can rotate or revoke a credential. To accept signed settings, the device needs the public key that belongs to the HQ signing key. Create a key pair with `api/scripts/generate-config-signing-key.py`.

## Configuration

The API and gateway read environment variables with the prefix `ACADIAHQ_`. The definitions are in `api/app/config.py` and `agent-gateway/gateway/config.py`.

| Variable | Meaning |
|---|---|
| `ACADIAHQ_ENV` | `production` if not set. `make run` sets `dev` |
| `ACADIAHQ_DATABASE_URL`, `ACADIAHQ_REDIS_URL` | PostgreSQL and Redis addresses |
| `ACADIAHQ_PUBLIC_BASE_URL` | `https` address of HQ, as browsers reach it |
| `ACADIAHQ_OIDC_ISSUER`, `ACADIAHQ_OIDC_CLIENT_ID`, `ACADIAHQ_OIDC_CLIENT_SECRET` | Sign-in service |
| `ACADIAHQ_SESSION_SECRET_KEY` | Signs browser sessions; at least 32 characters |
| `ACADIAHQ_CONFIGURATION_SIGNING_KEY_PATH` | Private key that signs device settings |
| `ACADIAHQ_S3_*` | Storage address, keys, bucket and region |
| `ACADIAHQ_CORS_ALLOW_ORIGINS` | Allowed web addresses, as a JSON list |
| `ACADIAHQ_GATEWAY_TLS_CERT_PATH`, `ACADIAHQ_GATEWAY_TLS_KEY_PATH` | Gateway certificate and key |
| `ACADIAHQ_GATEWAY_TLS_CLIENT_CA_PATH` | When set, devices must present a certificate from this CA |

In production HQ refuses to start with development secrets, `localhost` addresses, no signing key, or a gateway without TLS. Supply your own values for all of them.

## API

FastAPI serves interactive documentation at `http://localhost:8000/docs`. The development web server passes `/api/...` to the API without the prefix.

| Area | Paths |
|---|---|
| Sign-in, users, audit | `/auth`, `/users`, `/audit-log` |
| Devices and credentials | `/devices` |
| Settings and commands | `/devices/{id}/configuration`, `/devices/{id}/operations` |
| Telemetry, faults, logs, backups | `/devices/{id}/telemetry`, `/faults`, `/logs`, `/backups` |
| Updates | `/updates/artifacts`, `/updates/rollouts` |
| Alarms | `/alarms`, `/alarm-rules` |
| Live device status | `/ws/devices` (WebSocket) |

## Commands

| Command | What it does |
|---|---|
| `make doctor` | Check that Docker, Python and Node are installed |
| `make install` | Install the Python and web dependencies |
| `make run` | Start everything in the background |
| `make seed EMAIL=<email>` | Create the first tenant and administrator |
| `make logs` | Follow the logs of the background services |
| `make stop` | Stop everything, including the containers; data is kept |
| `make db-down` | Stop the containers; data is kept |
| `make migrate` | Apply the database migrations |
| `make test` | Run the API, gateway and web tests |
| `make lint` | Check the Python and web code |
| `make build` | Build the backend and web images |
| `make setup` | Check Docker and add missing plugins |
| `make ci` | Setup, image build, tests and lint |
| `make version` | Print the version |
| `make clean` | Remove dependencies, caches and logs |
| `make help` | List all targets |

## Testing

`make test` runs the API, gateway and web tests. It needs `make install` and the development containers (`make db-up`).

## Repository layout

| Path | Contents |
|---|---|
| `api/` | FastAPI service and tests |
| `agent-gateway/` | gRPC gateway for devices, test client and tests |
| `web/` | Vue web app |
| `proto/` | Device protocol (`agent.proto`) |
| `migrations/` | Alembic database migrations |
| `infra/` | Compose file for development services |
| `infra/e2e/` | End-to-end test with the device daemon |
| `docker/` | Image files and the incomplete Compose stack |
| `tools/` | Repository checks |
| `docs/` | Overview and diagram |

## How it fits

![How Acadia-HQ fits in](docs/diagrams/system.drawio.svg)

Its agent gateway serves the `AgentLink` gRPC service for devices. The device-side client is the restored `hq_agent` in Acadia-Configuration (pairing, heartbeat, signed configuration writes, command acks, telemetry), which is the device's HQ agent.

## Documentation

- [Overview](docs/overview.md)
- [Getting started](docs/getting-started.md)
- [End-to-end test](infra/e2e/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
