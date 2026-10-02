# Async: native vs PawnPlus

[PawnPlus](https://github.com/IllidanS4/PawnPlus) is the reference for task-based
async on SA-MP/open.mp, so it's the honest thing to measure against. Short version:
for ordinary single-threaded async work pawn-x now matches it and is leaner about
it, while PawnPlus still wins on raw generality, threading, and maturity. None of
this is a knock on PawnPlus. A lot of the gaps are trade-offs we chose on purpose.

## Native async is opt-in, PawnPlus is the default

pawn-x's `async`/`await` keywords are off by default. They turn on only when you
`#include <async>` (the include emits `#pragma pawnx_async`); the generator `yield`
keyword is the same, enabled by `#include <foreach>` (which emits
`#pragma pawnx_yield`). A script that includes neither keeps `async`, `await`, and
`yield` as ordinary identifiers.

Two reasons for that default, one practical and one about capability.

The practical one: reserving `async`/`await`/`yield` unconditionally clashed with
PawnPlus. PawnPlus provides its own `async`/`await`/`yield` syntax through its
`PP_SYNTAX_ASYNC` / `PP_SYNTAX_AWAIT` / `PP_SYNTAX_YIELD` macros, and two tools
fighting over the same three words is a problem no user should have to work around.
Unconditional reservation also broke any existing code with a variable or parameter
named `async`, `await`, or `yield`. Making the keywords opt-in removes both
problems: if you do not opt in, the words are yours (or PawnPlus's) to use.

The capability one, and the reason the default is *off* rather than *on*: for
general gamemode work PawnPlus's async is more capable than pawn-x's native async,
so it should not be crowded out of the keywords. PawnPlus is a full-AMX-state
snapshot coroutine. At a suspend it uses the AMX SLEEP mechanism and saves the
entire machine state (registers plus a copy of the whole stack and heap region),
restoring it byte-for-byte on resume. So any frame at any call depth survives a
suspend: by-reference parameters, unsized arrays, awaits inside nested non-async
helpers, and multi-field results all just work, with no function coloring.

pawn-x native async is a compiler-only transform. Locals that must survive a suspend
are lifted into a heap state block; it needs no plugin and is cheaper at runtime,
but it has real limits (see the matrix below): functions must be marked `async` and
that propagates up callers (function coloring), calling an `async` function without
`await` yields a token instead of the value (a silent footgun), and by-reference
params, unsized arrays, and awaits in a non-async nested helper cannot cross a
suspend. Multi-field results need a side buffer.

So native async stays available and plugin-free for code that wants it, but it is
opt-in so it coexists with PawnPlus (see [[Async PawnPlus Interop]]) rather than
competing for the keywords, and PawnPlus's full-snapshot async remains the default
choice for general gamemode work where those capabilities matter. The Harwana
gamemode is the motivating real case: it moved its coroutine layer back to PawnPlus
for exactly these reasons while keeping the rest of its pawn-x migration.

The two are built completely differently, which explains most of the table:

- **PawnPlus** is a runtime *plugin*. It suspends by snapshotting the AMX machine.
  `amx::reset` `memcpy`s the whole stack and heap for that call and restores it on
  resume.
- **pawn-x** is a *compiler* transform. It lifts a coroutine's locals into a
  data-segment block so there's nothing to snapshot, and emits the state machine
  inline. No plugin, no new opcode.

## Feature matrix

| Capability | pawn-x native | PawnPlus |
|---|---|---|
| Suspend/resume, `await asyncFn()` compose | ✅ | ✅ |
| Scalars across await | ✅ (lifted) | ✅ (snapshot) |
| 1-D / multi-dim arrays, strings across await | ✅ (lifted) | ✅ (snapshot) |
| `task_all` / `task_any` combinators | ✅ [[Async Combinators]] | ✅ |
| Faults (`task_set_error`) + auto-raise | ✅ [[Async Faults]] | ✅ |
| Timer / callback awaitable | ✅ [[Async Host Adapter]] (validated) | ✅ |
| `await` inside a loop (leaf) | ✅ | ✅ |
| `await` mid-expression (operator operand) | ✅ (operand spill) | ✅ |
| Clean lifetime / no leak | ✅ | ✅ |
| Runs with **no plugin** | ✅ | ❌ (plugin required) |
| Copies only live locals | ✅ | ❌ (whole stack + heap) |
| Compile-time rejection of unsupported cases | ✅ (096/099/265/267/268/269) | n/a |
| `await` at arbitrary call-stack depth (nested non-async frame) | ❌ error 265 | ✅ |
| Composed `await asyncFn()` mid-expression / in a loop | ❌ 099 / 269 | ✅ |
| Leaf await as a non-final call argument | ❌ 099 | ✅ |
| Implicit fault auto-raise (unhandled leaf fault bubbles up) | ❌ (explicit `Async_Fail`) | ✅ |
| Real OS threads (`threaded` blocks) | ❌ (single-threaded) | ✅ |
| Cross-`.amx` await | ❌ | ✅ |
| Multi-result binding `await X() -> (a, b)` | ❌ | ✅ |
| Containers / reflection / variant / string ops | ❌ (async only) | ✅ (big library) |
| JIT-compat | ⚠ unverified | ✅ |
| Maturity | experimental, on a branch | mature, widely used |

## Where native wins, plainly

- **No plugin.** One `.amx` build runs on samp03svr *and* open.mp. Nothing to load,
  nothing to version against the server.
- **Leaner.** Only the coroutine's own lifted locals (plus any live expression
  temporaries) move, typically a dozen-ish cells. PawnPlus copies the whole stack
  and heap on every suspend because, as a plugin bolted onto an unmodified compiler,
  it has no idea which locals are live. pawn-x knows at compile time, so it copies
  exactly what's needed, or for lifted locals, nothing at all.
- **Compile-time diagnostics.** The cases native *can't* do are rejected at compile
  with a specific error, not miscompiled at runtime. (Chasing down the couple of
  silent-miscompile paths that used to exist and turning them into clean errors was
  most of the work, honestly.)
- **Clean `return`-to-awaiter.** No `yield true` dance to force the enclosing public
  to return.

## Where PawnPlus wins

The gaps cluster into two groups.

**Generality of "await anywhere."** Because PawnPlus snapshots the entire machine,
you can `await` literally anywhere: deep inside a non-async helper, mid-expression
as a call argument, composed inside a loop. pawn-x lifts only the *async function's*
locals, so it covers the common shapes (loops, operator-operand mid-expression) and
cleanly rejects the rest. Suspending inside a nested non-async frame is the one
that's genuinely architectural, since it needs a full stack snapshot, which is
exactly the design we didn't take.

**Breadth and maturity.** PawnPlus is a whole library: threading, containers,
reflection, variants, string ops, not just async. It's shipped and battle-tested;
pawn-x async is experimental and lives on a branch.

## When to use which

Native async is opt-in: you only get its keywords once you `#include <async>`, so
choosing it is a deliberate per-script decision.

- **Reach for native** when you want no plugin, a small `.amx`, deterministic
  compile-time behaviour, and your async needs are the normal ones: wait on a timer
  or callback, keep some locals across the wait, fan a few operations in, handle
  errors.
- **Reach for PawnPlus** when you need await in places native rejects (nested
  frames, arbitrary expression positions), real threading, cross-script tasks, or
  the rest of its library, or when you just want the mature, proven option.

And you don't actually have to pick. See [[Async PawnPlus Interop]]: they coexist on
one server, and one `.amx` can use both.
