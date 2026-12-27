# Getting started with Acadia-HQ

## Prerequisites

- Docker with Compose v2, Python 3.12 or newer, Node.js 22 or 24.

```bash
make doctor
make install
```

## Build

```bash
make build   # web and backend Docker images
```

## Run

```bash
make run                     # database, API, gateway and web
make seed EMAIL=you@example.com
make logs
make stop
```

## Test

```bash
make test
make lint
```

## Troubleshooting

- The OIDC issuer host must be the same for every client. Set `ACADIAHQ_OIDC_ISSUER` if auto-detection picks the wrong address (see [overview](overview.md)).
