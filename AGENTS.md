# AGENTS.md

`boapi` is a pure-Blood (`0.0.30`) spec-first OpenAPI 3.0 & 3.1 to Blood code generator (`namespace boapi`) with a checked-in end-to-end workspace member in `examples/petstore`.

## Workflow

- Toolchain is pinned to `0.0.30` in `workspace.blood`.
- Inner loop: `blood test`
- Full finish gate:
  ```sh
  blood check
  blood lint
  blood test
  blood build boapi.main -o target/boapi
  ./target/boapi check --config examples/petstore/boapi.toml
  (cd examples/petstore && blood check && blood lint && blood test)
  ```
- Whenever you modify code generation (`src/gen_models.blood`, `src/gen_server.blood`, `src/gen_sdk.blood`, `src/manifest.blood`), regenerate `examples/petstore` via `./target/boapi generate --config examples/petstore/boapi.toml` and verify the full workspace still compiles, lints cleanly, and passes tests.
- Prefer `--json` flags (`boapi inspect --json`, `boapi lint --json`, `boapi diff --json`, `boapi check --json`) when automating workflows.
- Follow Blood 0.0.30 rules: pure Blood, zero FFI, explicit `pub`/`priv`, `//` & `///` comments only (no `/* */`), `$$` for literal `$` inside strings, and minimal capabilities. Root `Grant` entries need `source:`. `impl` blocks and `impl`/`layer` operations stay bare (no `pub impl`, and no `pub`/`priv` on `impl` methods). Live `http.Client.Host` / `http.Client.Live` callers must provide a `tls.Tls` layer (`tls.Unaudited`, `tls.awslc.Live` with `tls.awslc.Sys`, or `tls.Disabled`). YAML specs load with `yaml.Doc.parse`. Non-Windows AArch64 builds need Clang 18+ or Apple Clang 17+. Do not rebind a lent local while an inline slot borrow from it is live, and do not let a `view buf<T>` formed from a lent local escape (`view_escapes`).
