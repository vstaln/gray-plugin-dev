<div align="center">
  <img alt="gray-plugin-dev" src="assets/icon.svg" width="120" height="120" />
  <h1>gray-plugin-dev</h1>
  <p><strong>Scaffold a new gray plugin and run its conformance loop — the kit this ecosystem was built with.</strong></p>
  <p>
    <a href="https://gray.alignment.id">Website</a> ·
    <a href="https://github.com/vstaln/gray-plugin-dev">Source</a> ·
    <a href="https://github.com/vstaln/gray">gray</a>
  </p>
  <p>
    <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-1c1c20?style=flat-square&labelColor=0a0a0b" /></a>
    <a href="https://www.rust-lang.org"><img alt="Built with Rust" src="https://img.shields.io/badge/built%20with-rust-1c1c20?style=flat-square&labelColor=0a0a0b&logo=rust&logoColor=d4a373" /></a>
    <img alt="gray plugin" src="https://img.shields.io/badge/gray-plugin-1c1c20?style=flat-square&labelColor=0a0a0b&color=7aa2f7" />
  </p>
</div>

<br/>
```bash
gray plugin install plugin-dev
```

`gray-plugin-dev` is the developer's entry point to the gray plugin
ecosystem: stamp a working sidecar skeleton, then drive the
build-and-check loop until it passes the wire contract.

To make a plugin from a description, in the chat, use `/create` in Gray
essentials.

## Rust scaffolding

| Command | What it does |
|---|---|
| `/plugin-dev new <name> [--dir PATH]` | Stamps `Cargo.toml`, `src/main.rs`, `src/lib.rs`, `README.md`, `LICENSE` and a release workflow producing the tarball+sha256 shape the index expects. |
| `/plugin-dev check <dir>` | `cargo build` when the dir has a `Cargo.toml`, then `gray plugin check`. |

## Build and publish

`/maker` takes a Rust plugin from an empty folder to the store. It used to be
part of the account plugin.

```sh
gray plugin-dev maker new <name> [--dir D] [--description TEXT] [--no-repo]
gray plugin-dev maker check
gray plugin-dev maker build [--remote HOST]
gray plugin-dev maker release
gray plugin-dev maker publish [--remote HOST] [--dir PATH]
```

`new` scaffolds `~/grayplugins/gray-<name>` and, without `--no-repo`, its
GitHub repo. The rest act on the plugin in the current folder. `publish` is the
whole pipeline: ask the store whether you may, check, adopt an existing release
or build one, submit, confirm. It needs a login, from `gray account login`.

In the chat, `/maker new weather` runs at once. The other steps take minutes, so
`/maker publish` asks the agent to run the step in a shell.

`gray plugin-dev maker new` and `/plugin-dev new` stamp different skeletons:
the maker's is the one `publish` can ship.

## The stamped contract

Generated plugins implement the full sidecar protocol out of the box:

- `manifest` argv + `plugin/manifest` wire method
- NDJSON-over-stdio with stdout kept wire-only (logs go to stderr)
- exactly one reply per request `id`, silence on notifications,
  prompt EOF/shutdown exit, `-32601` on unknown methods
- a sample tool + command wired end to end so `check` passes immediately
- a top-level `description` — the line the slash menu shows when a command
  declares no description of its own
- `command_descriptions` — `{"/<name>": "..."}` for each command the plugin claims
- `completion` entries as `{"arg": "...", "description": "..."}` objects — the
  slash menu lists `/<name> <arg>` rows with that text; bare strings still
  complete, they just show no description

## Build from source

```sh
cargo build --release
gray plugin check ./target/release/plugin-dev
```

## License

MIT
