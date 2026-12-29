# Contributing to Tevir

Start with an [issue](https://github.com/DeandreT/tevir/issues). For a bug,
describe the controller and agent platforms, screen layout, where focus
started and what happened on each node. For a feature, explain the
interaction you want and why. Keep the pull request focused on that change.

## Local checks

Run commands from the workspace root. `rustup` reads the
[pinned Rust toolchain](rust-toolchain.toml), including rustfmt and Clippy.
On Ubuntu, the [CI workflow](.github/workflows/ci.yml) uses `libgtk-3-dev`
and `libappindicator3-dev`. For desktop checks use Windows or a Linux
Wayland session with the relevant desktop portals.

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace
```

To check configuration handling and inspect the local session:

```sh
cargo run -p tevir -- check examples/controller.toml
cargo run -p tevir -- check examples/agent.toml
cargo run -p tevir -- doctor
```

Launch the desktop with `cargo run -p tevir`. See the [README](README.md)
for pairing and session setup. When changing focus routing, for example,
move across a configured edge, return and check that held input was
released on the old node. Try a disconnect during the handoff too.

## Preserve the boundaries

Follow the [architecture](docs/architecture.md). Keep native handles and
key codes in `platform`, wire types in `protocol` and focus decisions in
`session`. Discovery alone must never establish trust. Keep pairing material,
credentials, clipboard contents and individual input events out of logs
and PR evidence.

## Describe the result

Use `Fixes #N` when the PR resolves the issue or `Part of #N` when more
work remains. Explain what changed for the person using Tevir, why and
what stays out of scope. Call out changes to saved TOML, peer trust,
protocol compatibility, clipboard ownership or focus state.

- Report commands and results for the current revision. For documentation
  alone, verify links and commands against the source and run `git diff --check`.
- For each platform and role you claim works, describe the live setup,
  action and outcome on each end. Name the Wayland compositor when relevant.
  Distinguish configuration checks from input delivered in a running session.
- Attach native before/after screenshots to the PR for UI changes. Use a
  short recording for focus movement or other interactions. Keep these out
  of Git. For performance claims, give before/after measurements under the
  same network and workload conditions.
- Refresh affected evidence when the code changes. State what you could
  not exercise and describe any remaining problems and their impact.
