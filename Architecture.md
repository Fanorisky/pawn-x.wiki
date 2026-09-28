# Architecture

pawn-x splits into two pillars, and the dividing line is simple: *when does the
information exist?*

## Compiler pillar

Anything known at compile time is native codegen in the modified Pawn compiler:

- `___` varargs ([[Varargs]])
- `foreach` keyword + `set*` natives ([[Iteration]])
- `iterfunc` generators ([[Generators]])
- `hook` keyword + `hook:N` priority ([[Hooks]])

These emit plain AMX bytecode with no new opcodes, so the `.amx` runs on any AMX
host. The only part that needs a server-side plugin is the `set*` operations
(`iterset`), because those are natives.

## Companion pillar (`dynhook`)

Then there's the runtime-only stuff, the things a compiler simply can't know:
which handlers exist at a given moment, callbacks decided at runtime. That's a
legacy plugin that inline-hooks `amx_Exec` (via subhook) and keeps the hook chains
in C++. See [[Runtime Hooks]] and [[Portability]].

## How hook ordering is decided (vs YSI)

| system | order by | when | mechanism |
|---|---|---|---|
| plain Pawn (ALS) | include order | compile | macro layering |
| **YSI y_hooks** | numeric suffix + priority | **runtime/init** | **scan + sort + rewrite the AMX public table** |
| pawn-x `hook` | source order, or `hook:N` | **compile** | stable-sorted codegen, by address |
| pawn-x `dynhook` | registration order | runtime | C++ list, mutable |

The core difference is where ordering happens. YSI decides it by scanning and
rewriting the AMX at runtime. That's flexible, but it's also fragile,
JIT-sensitive, and needs `y_amx`/`fixes`. pawn-x decides order structurally
instead: compile-time source order or `hook:N`, or explicit runtime registration,
with no VM surgery at all.

## Why no bytecode scanning

YSI's `Hooks_SortPublics()` literally sorts the public-function table in memory and
patches the AMX header's public count. That's what lets it reorder hooks at
runtime, and also what makes it brittle. pawn-x never touches any of that. The compiler emits the
dispatcher directly, and `dynhook` dispatches through the documented
`amx_FindPublic` + `amx_Exec` API. (There's a subhook on `amx_Exec` itself for
transparent interception, but that's a stable, well-trodden technique, not header
rewriting.)

## Data model note

The set is a *value-set* (sorted distinct values), unlike YSI's *index-set*
(value == slot, bounded by `<cap>`). [[Iteration]] has the trade-off.
