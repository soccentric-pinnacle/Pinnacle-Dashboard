# Pinnacle-Dashboard

## Overview

Pinnacle-Dashboard is the operator web console for the Pinnacle test platform. It is a TypeScript Next.js application (`webui`) with a Python contract-test package, and runs in a browser or a Docker container.

## How it fits

![How Pinnacle-Dashboard fits in](docs/diagrams/system.drawio.svg)

It calls the REST API of Pinnacle-Server, by default at `http://localhost:8080` (set with `NEXT_PUBLIC_PLATFORM_SERVER`).

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
