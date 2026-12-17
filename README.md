# kataloft-runtimes

Pinned runtime builds that Kataloft downloads to run learners' code in the browser. Nothing here
runs on its own.

The files live in this repository's releases, not in its git history. Kataloft pins every file by
release tag and SHA-256 and rejects any file that does not match, so a release's files are never
replaced: a new build gets a new tag.

## Releases

### `rust-mulhi-1` — Rust

WebAssembly `rustc` and the `wasm32-wasip1` sysroot, with a lowering for the high half of a 64-bit
multiply. Built by `a-lundsgaard/wasm-rustc`, which first published the same files as its release
`artifacts-leetoff-mulhi-1`. Used by `pnpm rust:runtime`; the release notes record the build's
inputs and the hashes.

### `csharp-<hash>` — C#

Roslyn on the .NET browser WebAssembly runtime, with the .NET reference assemblies, Roslyn's
completion, signature help and hover for the editor, and the judging library that judged runs
report through. Built reproducibly by `pnpm csharp:runtime:build` in Kataloft (ADR 128), which
prints the tag: `csharp-` and the first 8 hex digits of the archive's SHA-256. Used by
`pnpm csharp:runtime`.

The current build is `csharp-51ea66bc`, first committed to `a-lundsgaard/leetoff-runtimes` at
`6b9d32b`.
