# Acadia-HQ

## Overview

Acadia-HQ is the cloud fleet-management service for Acadia devices. It has a Python API, a gRPC agent gateway, a web client, database migrations and a Docker Compose setup with Postgres, MinIO and Redis.

## How it fits

![How Acadia-HQ fits in](docs/diagrams/system.drawio.svg)

Its agent gateway serves the `AgentLink` gRPC service for devices. The device-side client is the restored `hq_agent` in Acadia-Configuration (pairing, heartbeat, signed configuration writes, command acks, telemetry), which is the device's HQ agent.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
