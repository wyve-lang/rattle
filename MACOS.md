# Rattle for the Mac, as Wyve uses it

This branch, `macos`, is the official [Rattle](https://github.com/anthropics/rattle) with one thing added: it can write
programs for Apple silicon (`--target arm64-macos`) and for ARM64 Linux (`--target aarch64-linux`). The branch `main` is
the official one, unchanged.

Wyve's compiler, `wyvec`, is written in Rattle. Its Mac binary is made with this compiler, on Linux.

## Where it comes from

- The official Rattle, commit `3237c1496bb7566637d2bacf51c67d8c984d4e56`.
- The ARM64 backend, `rattle/compiler/backend/arm64`, and the options that reach it, from
  [xymoxy/rattle](https://github.com/xymoxy/rattle), tag `v0.1.4-arm64-macos`, under the same Apache-2.0 license.

No binary of that project is used. The official compiler builds this branch from source.

## What was left out, or is different here

- **The prover is the official one.** The port also changed `compiler/proving`, so that a library can have a verdict.
  That is left out: what counts as proved here is what counts as proved in the official Rattle.
- **The standard library and the x86-64 runtime are the official ones.** The port added `fork`, `execve`, `io_uring` and
  other calls to them.
- **The default target is x86-64 Linux**, as in the official Rattle.
- **A verdict refuses the ARM64 targets.** Only `build --unproved` and `arm64-link` take them.

## What is proved, and what is not

A crate's own proofs hold as they do with the official Rattle. **No proof is about the ARM64 code generator.** It is
tested: `wyvec` for the Mac has to give the same output as `wyvec` built by the official Rattle.

## Building it

On x86-64 Linux, with an official compiler:

```sh
cd rattle && RATTLE_LAST_STAGE=3 ./bootstrap.sh /path/to/official/rattle
```

**Do not use stages 4 and 5 for ARM64.** With `-O3`, the official optimizer makes a wrong compiler out of right source: in
`preserve`, in `backend/arm64/src/buf/promote.rt`, the offsets -3, -5 and -7 of the saved registers all become -1. The
programs that this compiler writes for the Mac stop with a bus error at the start. The compilers of stages 2 and 3 do not
have this: both write the same bytes.
