# Contributing

Keep pull requests focused. Preserve the write-safety contracts. Use English for product and documentation copy.

## Set up a local workspace

You need Windows, Bun 1.x, Rust with the MSVC toolchain, and the Tauri prerequisites.

Install dependencies and start the native app:

```powershell
bun install
bun run tauri dev
```

For frontend work, open the in-memory demo. The demo does not access VirtualDJ files:

```text
http://127.0.0.1:3000/?demo&page=dashboard&state=problem
```

## Check your changes before a pull request

Run these commands:

```powershell
bun run verify
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets --all-features -- -D warnings
```

Do not weaken backup, optimistic concurrency, atomic commit, no-clobber, journal, lease, or recovery behavior. When behavior changes, add the smallest relevant regression test.
