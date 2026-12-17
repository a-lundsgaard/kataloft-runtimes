# kataloft-runtimes

Pinned runtime builds that Kataloft downloads to run learners' code in the browser. Nothing here
runs on its own: Kataloft pins every file by SHA-256 and rejects any file that does not match, so
a changed build is published under a new name instead of replacing an existing file.

Files reach Kataloft in one of two ways, matching how each runtime's preparation script pins them:

- **Release assets** — pinned by release tag. A release's files are never replaced; a new build
  gets a new tag.
- **Committed files** — pinned by this repository's commit, so earlier archives stay reachable
  at the commits that added them.

## Rust: release `rust-mulhi-1`

WebAssembly `rustc` and the `wasm32-wasip1` sysroot, with a lowering for the high half of a 64-bit
multiply. Built by `a-lundsgaard/wasm-rustc`, which first published the same files as its release
`artifacts-leetoff-mulhi-1`. Used by `pnpm rust:runtime`; the release notes record the build's
inputs and the hashes.

## C#: `csharp/csharp-runtime-51ea66bc2baeb302.tar.gz`

Roslyn on the .NET browser WebAssembly runtime, with the .NET reference assemblies, Roslyn's
completion, signature help and hover for the editor, and the judging library that judged runs
report through. Built reproducibly by `pnpm csharp:runtime:build` in Kataloft (ADR 128) and first
committed to `a-lundsgaard/leetoff-runtimes` at `6b9d32b`. Used by `pnpm csharp:runtime`.

- SHA-256: `51ea66bc2baeb3029586c5490d1ea54ee7cdab434ad84e270aa70b8c8019a286`
- Bytes: 15398776
