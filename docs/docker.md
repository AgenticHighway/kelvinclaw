# Docker Setup for KelvinClaw

This repository includes Docker Compose configuration for running KelvinClaw services.

## Quick Start

### Basic Setup

```bash
# Copy environment template
cp .env.example .env

# Build the images and start the gateway
docker compose up -d

# Run a single prompt
docker compose run --rm kelvin-host --prompt "hello"
```

`kelvin-host` is a one-shot CLI, so `docker compose up` shows it exiting with `missing prompt`.
That is expected; the gateway keeps running.

### Full Setup (All Services)

```bash
# Start gateway, host, and registry
docker compose --profile full up
```

## Services

### Core Services (always started)

- **kelvin-host**: The main Kelvin agent runtime. Interactive CLI — invoke with `docker compose run --rm kelvin-host --prompt "..."`. Not an HTTP service; exposes no ports.

- **kelvin-gateway**: WebSocket gateway for agent channel ingress.
  - Port: `34617` (WebSocket, configurable via `KELVIN_GATEWAY_WS_PORT`)
  - Port: `34618` (ingress bind, configurable via `KELVIN_GATEWAY_INGRESS_PORT`)

### Optional Services (Profile: `registry` or `full`)

- **kelvin-registry**: HTTP plugin registry for plugin discovery.
  - Port: `34619` (configurable via `KELVIN_PLUGIN_REGISTRY_PORT`)

### TUI Client (Profile: `tui`)

- **kelvin-tui**: Terminal UI client that connects to `kelvin-gateway` over the internal Docker network.
  - Usage: `docker compose --profile tui run --rm kelvin-tui`

### Test Runner (Profile: `test`)

- **kelvin-test**: Tests execute during `docker compose build`, not at container runtime.
  - Build: `docker compose build kelvin-test`
  - Quick lane: `KELVIN_TEST_LANE=quick docker compose build kelvin-test`

## Configuration

Edit `.env` to customize:

```bash
RUST_LOG=debug                      # Set logging level (debug, info, warn, error)
KELVIN_GATEWAY_WS_PORT=34617        # Change gateway WebSocket port
KELVIN_GATEWAY_INGRESS_PORT=34618   # Change gateway ingress port
KELVIN_PLUGIN_REGISTRY_PORT=34619   # Change registry port
```

### Model Provider

Set `KELVIN_MODEL_PROVIDER` and the corresponding API key in `.env`:

| Provider | `KELVIN_MODEL_PROVIDER` | API key env var |
|---|---|---|
| Echo (default, no key needed) | `kelvin.echo` | — |
| Anthropic | `kelvin.anthropic` | `ANTHROPIC_API_KEY` |
| OpenRouter | `kelvin.openrouter` | `OPENROUTER_API_KEY` |

The selected provider's plugin and `kelvin.cli` are installed automatically at startup.
Each start checks the plugin index, so it needs network access.

### Community Plugins

To install a community plugin into the running setup:

```bash
docker compose run --rm --entrypoint kelvin \
  -e KELVIN_PLUGIN_INDEX_URL=https://your-host/index.json \
  kelvin-host plugin install <plugin-id>
docker compose restart kelvin-gateway
```

The index must follow the v1 schema (`schema_version: "v1"`). See
`docs/plugins/plugin-index-schema.md` for the format.

## Common Commands

### Chat with kelvin-host in the foreground

```bash
docker compose run --rm kelvin-host --interactive
```

### Start all services in the background

```bash
docker compose --profile full up -d
```

### Start the TUI client

```bash
docker compose --profile tui run --rm kelvin-tui
```

### View logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f kelvin-gateway

# Follow new logs
docker compose logs -f --tail=50
```

### Stop services

```bash
docker compose down
```

### Remove volumes (clean slate)

```bash
docker compose down -v
```

### Run tests in container

```bash
docker compose build kelvin-test
```

### Quick test lane

```bash
# Inline:
KELVIN_TEST_LANE=quick docker compose build kelvin-test

# Or export first:
export KELVIN_TEST_LANE=quick
docker compose build kelvin-test
```

### Interactive shell in running container

```bash
docker compose exec kelvin-gateway bash
```

## Development Workflow

### With Live Code Changes

For development, rebuild the images after changing the source:

```bash
# Build fresh (without cache)
docker compose build --no-cache kelvin-gateway

# Rebuild and start
docker compose up -d --build
```

### Volumes

- `kelvin-home`: Persistent plugin and configuration data
- `kelvin-workspace`: Agent workspace data

## Troubleshooting

### Container won't start

Check logs:
```bash
docker compose logs kelvin-init kelvin-gateway
```

### Port already in use

Change the port mapping in `.env`:
```bash
KELVIN_GATEWAY_WS_PORT=34620       # Use 34620 instead of 34617
KELVIN_GATEWAY_INGRESS_PORT=34621  # Use 34621 instead of 34618
```

### Memory issues during build

Increase Docker's memory limit in Docker Desktop settings.

### Clear everything and start fresh

```bash
docker compose down -v --remove-orphans
docker system prune -a    # removes all unused images on this machine
docker compose up -d --build
```

## Network

Services are connected via the `kelvin-network` bridge network, allowing them to communicate using service names:
- `kelvin-gateway:34617` (WebSocket)
- `kelvin-gateway:34618` (ingress)
- `kelvin-registry:34619`

## Building Without Compose

To build just the runtime image:

```bash
docker build -f docker/Dockerfile.runtime -t kelvin-host:latest .
```

To run it, install the required `kelvin.cli` plugin into the volume once, then start a prompt:

```bash
docker run --rm -v kelvin-home:/kelvin --entrypoint kelvin \
  kelvin-host:latest plugin install kelvin.cli

docker run -it --rm \
  -e RUST_LOG=info \
  -v kelvin-home:/kelvin \
  kelvin-host:latest --prompt "hello"
```
