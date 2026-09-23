# pawn-x

**Native Pawn language features that replace YSI's script-side layer** — for the
open.mp / SA-MP Pawn compiler.

YSI implements varargs, iterators, and hooks with fragile script-side machinery
(macros, `#emit` assembly, runtime bytecode scanning/rewriting). pawn-x moves
those into the compiler and a small companion plugin, so you get the same
abilities — **cheaper, deterministic, ~19× smaller output, no bytecode surgery** —
as a standalone replacement for YSI (not a co-resident of it).

## Two pillars

- **Compiler** — everything known at compile time: [[Varargs]] (`___`),
  [[Iteration]] (`foreach` + `set*`), [[Generators]] (`iterfunc`), and
  [[Hooks]] (`hook`). Pure codegen, no new opcodes; the `.amx` runs on any AMX host.
- **Companion plugin** — the runtime-only piece: [[Runtime Hooks]] (`dynhook`) —
  add/remove/replace hook handlers while the server runs, and transparently
  intercept built-in callbacks. See [[Architecture]].

## Features vs YSI

| pawn-x | replaces |
|---|---|
| `___` varargs forwarding | `y_va` |
| `foreach` + `set*` natives (+ multi-dim) | `y_iterate` / `y_foreach` |
| `iterfunc` generators (+ stateful `&acc`) | y_iterate custom iterators |
| `<players>` / `<vehicles>` / `<actors>` | `Iterator:Player/Vehicle/Actor` |
| `hook` keyword (+ `hook:N`, `hook default`) | `y_hooks` (compile-time) |
| `dynhook` runtime hooks | *(YSI has no runtime equivalent)* |

Every feature was run on a real `omp-server` and diffed against YSI — see the
`experiments/*/RESULT.md` files in the repo.

## Start here

New to pawn-x → [[Getting Started]]. Coming from YSI → [[Migration from YSI]].
