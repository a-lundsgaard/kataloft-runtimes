# kataloft-runtimes

Pinned runtime builds that Kataloft downloads to run learners' code in the browser.

The files live in this repository's releases, not in its git history. Each release is
immutable: Kataloft pins every file by SHA-256 and rejects any file that does not match,
so a changed build gets a new tag instead of replacing the files of an existing one.

## Releases

| Tag | Contents | Used by |
|---|---|---|
| `rust-mulhi-1` | WebAssembly `rustc` and the `wasm32-wasip1` sysroot, with a lowering for the high half of a 64-bit multiply | `pnpm rust:runtime` |

Each release's notes record where its files were built and their SHA-256 hashes.
