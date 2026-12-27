# Acadia-HQ

## Overview

Acadia-HQ is the cloud fleet-management service for Acadia devices. It has a Python API, a gRPC agent gateway, a web client, database migrations and a Docker Compose setup with Postgres, MinIO and Redis.

## How it fits

![How Acadia-HQ fits in](docs/diagrams/system.drawio.svg)

Its agent gateway serves the `AgentLink` gRPC service for devices. The current code of the other Acadia repositories has no client for it; only the older Acadia-Configuration revision that meta-acadia pins contains one (`hq-agent`).

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
