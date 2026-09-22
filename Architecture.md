# Architecture

pawn-x is split into two pillars by **when the information exists**.

## Compiler pillar

Anything known at compile time is native codegen in the (modified) Pawn compiler:

- `___` varargs — [[Varargs]]
- `foreach` keyword + `set*` natives — [[Iteration]]
- `iterfunc` generators — [[Generators]]
- `hook` keyword + `hook:N` priority — [[Hooks]]

These emit **plain AMX bytecode with no new opcodes**, so the `.amx` runs on any
AMX host. The `set*` operations are the only part needing a server-side plugin
(`iterset`), because they are natives.

## Companion pillar (`dynhook`)

The runtime-only piece — things a compiler can't know: which handlers exist at a
given moment, callbacks decided at runtime. Implemented as a legacy plugin that
inline-hooks `amx_Exec` (via subhook) and keeps hook chains in C++. See
[[Runtime Hooks]] and [[Portability]].

## How hook ordering is decided (vs YSI)

| system | order by | when | mechanism |
|---|---|---|---|
| plain Pawn (ALS) | include order | compile | macro layering |
| **YSI y_hooks** | numeric suffix + priority | **runtime/init** | **scan + sort + rewrite the AMX public table** |
| pawn-x `hook` | source order, or `hook:N` | **compile** | stable-sorted codegen, by address |
| pawn-x `dynhook` | registration order | runtime | C++ list, mutable |

The core difference: YSI decides order by **scanning and rewriting the AMX at
runtime** (flexible, but fragile / JIT-sensitive, and needs `y_amx`/`fixes`).
pawn-x decides order **structurally** — compile-time source order / `hook:N`, or
explicit runtime registration — with **no VM surgery**.

## Why no bytecode scanning

YSI's `Hooks_SortPublics()` literally sorts the public-function table in memory
and patches the AMX header's public count. That is what makes it powerful but
brittle. pawn-x never does this: the compiler emits the dispatcher directly, and
`dynhook` dispatches through the documented `amx_FindPublic` + `amx_Exec` API
(plus a subhook on `amx_Exec` itself for transparent interception — a stable,
well-trodden technique, not header rewriting).

## Data model note

The set is a **value-set** (sorted distinct values), unlike YSI's **index-set**
(value == slot, bounded by `<cap>`). See [[Iteration]] for the trade-off.
