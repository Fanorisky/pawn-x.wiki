# pawn-x

**Native Pawn language features that replace YSI's script-side layer**, for the
open.mp / SA-MP Pawn compiler.

YSI implements varargs, iterators, and hooks with fragile script-side machinery:
macros, `#emit` assembly, runtime bytecode scanning and rewriting. pawn-x moves all
of that into the compiler and a small companion plugin, so you get the same
abilities (cheaper, deterministic, ~19× smaller output, no bytecode surgery) as a
standalone replacement for YSI, not a co-resident of it.

## Two pillars

- **Compiler.** Everything known at compile time: [[Varargs]] (`___`),
  [[Iteration]] (`foreach` + `set*`), [[Generators]] (`iterfunc`), [[Hooks]]
  (`hook`), and leaner [[Switch Codegen]] (range cases stop bloating the `.amx`).
  Pure codegen, no new opcodes; the `.amx` runs on any AMX host.
- **Companion plugin.** The runtime-only piece: [[Runtime Hooks]] (`dynhook`) to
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
| compact [[Switch Codegen]] (range cases) | *(stock-Pawn table bloat)* |

Every feature was run on a real `omp-server` and diffed against YSI; the
`experiments/*/RESULT.md` files in the repo have the captured output.

## Async / await *(experimental)*

Beyond the YSI-replacement work, there's a native `async`/`await` coroutine system.
It's the same territory [PawnPlus](https://github.com/IllidanS4/PawnPlus) covers,
but done in the compiler with no plugin and no new opcode. It lives on the
`feat/native-async` branch (not merged yet), and it's been run on a real
`omp-server`, resumed by real timers.

```pawn
async Countdown()
{
    await Async_Ms(1000);        // suspend on a real open.mp timer
    print("one second later");
}
```

Start at [[Async]]. The [[Async vs PawnPlus]] comparison and [[Async PawnPlus
Interop]] page (they run side by side, even in one `.amx`) are the interesting
reads.

## Start here

New to pawn-x? [[Getting Started]]. Coming from YSI? [[Migration from YSI]].
