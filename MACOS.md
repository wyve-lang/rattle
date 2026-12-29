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
cd rattle && ./bootstrap.sh /path/to/official/rattle
```

`.github/workflows/build.yml` does this from nothing: first the official compiler from the official source, then this one.

## A mistake of the port that is corrected here

In plain Rattle, `n as u32` needs a proof that the number fits. A build without proofs checks nothing, and `-O3` relies
on it. The backend used `as` to cut off negative numbers: with `-O3`, the offsets -3, -5 and -7 of the saved registers all
became -1, and the programs that this compiler wrote for the Mac stopped with a bus error at the start. Now its modules
are in the Rust dialect, where `as` does cut off, and where an overflow or a bad index stops the compiler.
