# Boldify MCP

Use this file as the single source of repository guidance for coding agents.

## Workspace

Keep dependencies pointing toward the core. The seven crates have separate roles:

- `parser` parses Markdown and HTML into the AST in `parser/src/ast.rs`. Preserve spans and source positions. Keep each parser's `supported_symbols()` in sync with what it accepts. Reject unsupported constructs with `ParseError::UnsupportedSymbol` and distinguish malformed HTML.
- `converter` renders AST nodes via `ToUnicode`. Put node dispatch in `converter/src/nodes/` and style transformations in `converter/src/handlers/`. Reuse grapheme and accent handling; preserve whitespace and emoji.
- `service::ContentService` owns the `convert` and `list_syntaxes` operations. Keep blank input returning an empty string and support both `md` and `markdown`.
- `mcp` exposes the `convert` tool, `boldify://syntaxes/{markdown,html}` resources and `convert-markdown` / `convert-html` prompts. Choose **exactly one** transport: `cli` uses stdio (logs go to stderr); `http` serves `/mcp` and `/health` on `AWS_LWA_PORT` (default 3000).
- `api-convert` and `api-syntaxes` are thin Lambda adapters. Keep shared HTTP behavior in `api-shared`; delegate business rules and supported syntax to the core.

Preserve existing French user-facing messages and match the test naming style in the surrounding module. Add targeted tests for behavior changes. For rendering changes, cover accented text, combined graphemes and emoji. Add end-to-end cases under `service/tests/integrations/<case>/` with exactly one `input.md` or `input.html` and an `output.txt`.

## Checks

Run from the root. Do not combine the transports with `--all-features`.

```sh
set -e
cargo fmt --check
for transport in cli http; do
  cargo clippy --locked --workspace --all-targets --features "mcp/$transport" -- -D warnings
  cargo test --locked --workspace --features "mcp/$transport"
  cargo build --locked --workspace --features "mcp/$transport"
done
```

For fast iteration use `cargo test -p parser`, `cargo test -p converter` or `cargo test -p service --test integrations`. Start one transport with `cargo run -p mcp --features cli` or `cargo run -p mcp --features http`.

When updating dependencies, check the workspace Rust minimum in `Cargo.toml`, refresh `Cargo.lock` using `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=fallback cargo update` and test both transports. For provider upgrades run `tofu init -backend=false -upgrade`, `tofu fmt -check -recursive` and `tofu validate` in `devops/terraform`. Review and commit the provider lock file. Local verification does not require access to deployment state or a live apply.
