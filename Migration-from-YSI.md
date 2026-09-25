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
