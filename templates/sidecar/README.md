# __PKG__

__DESC__

A sidecar plugin for [gray](https://github.com/vstaln/gray), scaffolded by
[gray-plugin-dev](https://github.com/vstaln/gray-plugin-dev).

## Install

```sh
gray plugin install __KEY__
```

## Develop

```sh
cargo test
gray plugin-dev maker check      # entry point + manifest handshake
gray plugin-dev maker publish    # check → build → release → publish to the gray registry
```

Bump `version` in `Cargo.toml` before each `publish`; the registry refuses to
republish a version.
