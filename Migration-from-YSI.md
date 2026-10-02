# Migration from YSI

pawn-x replaces YSI's language-tamer core (`y_va`, `y_iterate`/`y_foreach`,
`y_hooks`). It's a *standalone* replacement: it reserves `foreach`/`hook` as
keywords, so remove the YSI includes rather than keeping them alongside.

```pawn
// remove
#include <YSI_Coding\y_va>
#include <YSI_Data\y_iterate>
#include <YSI_Coding\y_hooks>
// add
#include <pawn-x>
```

Mixing them is a hard compile error (the pawn-x includes detect YSI and stop).

## What behaves differently (by design)

pawn-x is a native, cleaner take on YSI's script layer, not a byte-for-byte
drop-in. A few behaviors differ on purpose, and each has an upgrade path so
porting stays predictable.

**Hook default return is 0, not 1.** A hook chain with no `hook default` seeds
at 0 and ORs the hook returns, so it returns 1 if any hook claims the callback,
matching YSI's default-0 behaviour. YSI's overall implicit default is 1; the
couple of callbacks that need that get `hook default OnFoo = 1;`, which seeds at
1 and ANDs the chain (returns 1 only if every hook agrees), again like YSI. So
the combining matches YSI, only the implicit default differs. `HOOK_STOP` /
`HOOK_STOP_1` end the chain early with a forced 0 / 1.

**Priority runs higher-first, the opposite of YSI's `@N`.** `hook:100` runs
before `hook:0`; YSI's `@N` suffix runs the other way. A higher number reads as
more important, so it goes first. Upgrade: invert the numbers when porting
`hook Foo@N` to `hook:N Foo`.

**Construct keywords are reserved, so pawn-x and YSI cannot run together.**
`foreach`, `hook`, `task`, `ptask`, `inline`, and `iterfunc` are real compiler
keywords, not optional `__`-prefixed macros. The clean syntax is the whole point of
moving this into the compiler. The async keywords `async`, `await`, and `yield` are
opt-in: they are off by default (ordinary identifiers) and turn on only when their
include emits a pragma, `#include <async>` for `async`/`await`
(`#pragma pawnx_async`) and `#include <foreach>` for `yield` (`#pragma pawnx_yield`).
The newer hash intrinsics (`hash`/`ihash`/`fnv1`/`fnv1a`) are soft in call position
(usable as identifiers except directly before `(`). Upgrade: rename anything
that collides, and remove the YSI includes.

**New diagnostics are numbered 253+.** Stock Pawn leaves no free contiguous
error slots, so pawn-x's new errors live at 253 and up. The known trade-off,
raised by YSI's author, is that this range blocks future suppressible warnings.

Everything YSI's author flagged as an actual bug (removal-safe `foreach`,
calling your own `public` when it is also hooked, the empty-state guard, `set*`
const-correctness) was fixed, not kept.

## Varargs (see [[Varargs]])

| `y_va` | pawn-x |
|---|---|
| `f(const fmt[], va_args<>)` | `f(const fmt[], ...)` |
| `va_printf(fmt, va_start<1>)` | `printf(fmt, ___)` |
| `va_format(dst, size, fmt, va_start<3>)` | `format(dst, size, fmt, ___)` |
| `strcpy(d, va_return(fmt, va_start<3>), s)` | `format` into a local, `return` it |

## Iterators (see [[Iteration]])

| `y_iterate` | pawn-x |
|---|---|
| `new Iterator:Name<cap>` | `new name[cap]` |
| `new Iterator:Name[OUTER]<cap>` | `new name[OUTER][cap]` |
| `Iter_Add/Remove/Contains/Count` | `setadd/setremove/sethas/setlen` |
| `Iter_Clear` | `setinit` |
| `Iter_Free/Alloc/Random` | `setfree/setalloc/setrandom` |
| *(none)* | `setget(name, index)` |
| `foreach (new v : Name)` | `foreach (new v : name)` |
| `foreach (new v : Reverse(Name))` | `foreach (new v : Reverse(name))` |
| `Iterator:Player` / `Vehicle` / `Actor` | `<players>` / `<vehicles>` / `<actors>` (see [[Entity Iterators]]) |
| stateful custom iterator (Fib) | `iterfunc Name(&acc, cur, ...)` (leading ref = state) |

The model difference (index-set vs value-set) is in [[Iteration]]; it's identical
for ids `< cap`.

## Hooks (see [[Hooks]] / [[Runtime Hooks]])

| `y_hooks` | pawn-x |
|---|---|
| `hook Name()` + `y_unique` between bodies | `hook Name()` (no boilerplate) |
| `Y_HOOKS_CONTINUE_RETURN_1` / `_0` | `HOOK_CONTINUE` / `HOOK_CONTINUE_0` |
| `Y_HOOKS_BREAK_RETURN_0` / `_1` | `HOOK_STOP` / `HOOK_STOP_1` |
| `PRE_HOOK` / `CHAIN_ORDER` | `hook:N Name()` (higher first) |
| `HOOK_RET:Cb(){return 0;}` | `hook default Cb = 0;` |
| *(no runtime equivalent)* | `dynhook_add/remove/replace/intercept` |

## Out of scope

Other YSI libraries (`y_commands`, `y_ini`, `y_inline`, `y_timers`, `y_groups`, …)
aren't replaced by pawn-x and don't clash with it. Keep using them, or an open.mp
alternative.
