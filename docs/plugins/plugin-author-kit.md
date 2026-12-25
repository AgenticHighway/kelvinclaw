# Plugin Author Kit

Kelvin provides an authoring flow that does not require modifying root crates or
reading Kelvin runtime internals.

## Commands

Add `scripts/` to `PATH`:

```bash
export PATH="$PWD/scripts:$PATH"
```

Then use:

```bash
kelvin-plugin-dev.sh <new|test|pack|install|index-install|verify|smoke> ...
```

These are developer commands. The `kelvin plugin` CLI covers `install`, `uninstall`,
`update`, `search`, `info`, `list` and `status`.

If you want a reproducible container instead of local Rust setup, use the
repo-owned Ubuntu 24.04 author image through:

```bash
scripts/plugin-author-docker.sh -- bash
```

That is the supported Docker authoring path for plugin contributors.

## Minimal Flow

```bash
scripts/kelvin-plugin-dev.sh new --id acme.echo --name "Acme Echo" --runtime wasm_tool_v1
scripts/kelvin-plugin-dev.sh test --manifest ./plugin-acme.echo/plugin.json
scripts/kelvin-plugin-dev.sh pack --manifest ./plugin-acme.echo/plugin.json
scripts/kelvin-plugin-dev.sh install --package ./plugin-acme.echo/dist/acme.echo-0.1.0.tar.gz
scripts/kelvin-plugin-dev.sh verify --package ./plugin-acme.echo/dist/acme.echo-0.1.0.tar.gz
```

For model plugins, use the dedicated guide:

- [docs/plugins/build-a-model-plugin.md](build-a-model-plugin.md)

For tool plugins, use the dedicated guide:

- [docs/plugins/build-a-tool-plugin.md](build-a-tool-plugin.md)

`scripts/kelvin-plugin-dev.sh new` creates a working source project for both runtimes with:

- `plugin.json`
- `src/lib.rs`
- `Cargo.toml`
- `build.sh`
- `Makefile`
- a compiled `payload/plugin.wasm`

## Templates

Reference templates:

- `templates/plugin-author-kit/wasm_tool/plugin.json.template`
- `templates/plugin-author-kit/wasm_model/plugin.json.template`

For new model plugins, prefer the generic host-routed `provider_profile` object
instead of the legacy provider-specific host import. The profile object declares
the provider id, protocol family, auth env vars, base URL, endpoint path, and
default allowlist hosts.

The maintained example source crates are:

Model plugins:

- `plugins/kelvin-anthropic-plugin`
- `plugins/kelvin-openrouter-plugin`

Tool plugins:

- `plugins/kelvin-websearch-plugin`

Use the example in Docker with:

```bash
scripts/plugin-author-docker.sh -- bash -lc 'cd plugins/kelvin-anthropic-plugin && ./build.sh'
```

## Signing

Local/community development plugins can stay `unsigned_local`. Kelvin warns on
install for that quality tier, but still allows the plugin to install.

The supported local loop is (`smoke` works for model plugins only):

```bash
scripts/kelvin-plugin-dev.sh pack --manifest ./plugin.json
scripts/kelvin-plugin-dev.sh install --package ./dist/<id>-<version>.tar.gz
scripts/kelvin-plugin-dev.sh smoke --manifest ./plugin.json
```

`smoke` runs `./build.sh` when present, packs the plugin, installs it into a
local plugin home, auto-installs `kelvin.cli` if needed, and then runs
`kelvin-host`. If the model provider API key is missing, a clear
`<ENV> is required` failure is treated as a successful no-key smoke.

```bash
scripts/plugin-sign.sh \
  --manifest ./plugin-acme.echo/plugin.json \
  --private-key /path/to/ed25519-private.pem \
  --publisher-id acme \
  --trust-policy-out ./trusted_publishers.acme.json
```

## Compatibility Matrix

`scripts/kelvin-plugin-dev.sh test` checks plugin compatibility against one or more core versions:

```bash
scripts/kelvin-plugin-dev.sh test --manifest ./plugin.json --core-versions "0.1.0,0.2.0"
```

This is deterministic and intended for CI gates.
