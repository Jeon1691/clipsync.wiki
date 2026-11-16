# ClipSync Technical Wiki

ClipSync is an end-to-end encrypted clipboard tool that synchronizes text, images, and files across macOS, Linux, and Windows. This wiki introduces the structure and behavior of the current Rust implementation for developers exploring the project.

## Reading guide

| Page | What it covers |
| --- | --- |
| [Architecture](Architecture) | Client, shared core, relay, and process boundaries |
| [Repository structure](Repository-Structure) | The 12 crates, directories, and code entry points by feature |
| [Pairing and sync](Pairing-and-Sync) | Code-based pairing, encrypted transfers, receiving, and reconnection |
| [Security and storage](Security-and-Storage) | Trust model, key and token storage, and current guarantees |
| [Development and testing](Development-and-Testing) | Builds, tests, regression checks, coverage, and CI |
| [Relay operations](Relay-Operations) | TLS configuration, in-memory state, restarts, and observability |

## End-to-end flow

After two devices pair, each client stores its keys locally. The client core then detects clipboard changes, encrypts the content, and sends it through the WebSocket relay. The receiving device validates and decrypts the item before applying it to its clipboard or inbox. The relay can see routing metadata and ciphertext.

The CLI and desktop app share local storage and the per-user daemon. Mobile apps call the core through this repository's UniFFI library; the Swift/Kotlin applications and their platform clipboard handling live in separate repositories.

## Documentation baseline

- Reviewed source: [master commit `76c63f9`](https://github.com/Jeon1691/clipsync/commit/76c63f9eeb376edb7259b9c9962c6eeb1a78c858), dated 2026-11-16.
- The workspace package version is `0.2.0`, with a minimum Rust version of `1.95`. This baseline includes changes merged after the v0.2.0 release.
- For detailed APIs, fields, and errors, consult the repository's [interface reference](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/docs/interfaces.md).
- When behavior changes, review the related wiki text and diagrams together with the repository's `docs/` files. The wiki is a separate Git repository and is not synchronized automatically.

## Project links

[Source repository](https://github.com/Jeon1691/clipsync) · [Installation and usage](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/README.md) · [Releases](https://github.com/Jeon1691/clipsync/releases) · [Contributing](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/CONTRIBUTING.md) · [Private vulnerability reporting](https://github.com/Jeon1691/clipsync/blob/76c63f9eeb376edb7259b9c9962c6eeb1a78c858/SECURITY.md)
