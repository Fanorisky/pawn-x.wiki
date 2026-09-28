# Timers (`task` + `<timers>`)

pawn-x covers timers two ways: the native **`task`** keyword for auto-registered
repeating timers, and the thin **`<timers>`** wrappers for on-demand scheduling.

## `task`: native, auto-registered

```pawn
task Announce[60000]()               // fires every 60000 ms, no boilerplate
{
    SendClientMessageToAll(-1, "server still up");
}
```

That is the whole declaration. The compiler hoists the body into a hidden public
and **synthesises its `SetTimer` registration at compile time**, chaining it onto
`OnGameModeInit` / `OnFilterScriptInit` through the [[Hooks]] machinery. No
manual `SetTimer`, no `forward`/`public`, and crucially **no runtime
public-table scan** (the `@yT_` bytecode scan + `#emit` that made YSI's
`y_timers` fragile).

`task` is the native replacement for YSI `task`: repeating, no arguments (an
auto-registered timer has no value to pass, so arbitrary arguments are not a
`task` feature; use `Timer_RepeatEx` or [[Async]] for that). Deferred/stateful
work is [[Async]] (`await Async_Ms(ms)`), which keeps locals alive across the
wait.

## `ptask`: per-player

```pawn
#include <ptask>

ptask PlayerTick[1000](playerid)     // fires every second, for every player online
{
    // ... runs once per connected player, with their id ...
}
```

`ptask Name[interval](playerid)` is the per-player variant. The compiler hoists
the body to `@pt_Name(playerid)` and synthesises a no-argument dispatcher
`@ptd_Name()` (the one actually registered with `SetTimer`) that loops the
`<players>` set and calls the body per id, through a `Callback:` indirect call:
`__ptask_dispatch(cb) { foreach (new i : Player) cb(i); }`. Needs an explicit
`#include <ptask>` (it pulls `<players>`, so it is kept out of the `<pawn-x>`
umbrella); exactly one by-value `playerid` parameter.

Requires a host `SetTimer` native (present in any SA-MP / open.mp script). Both
`task` and `ptask` are **validated on a live open.mp 1.5.8 server** (each fires
9 times over 3 seconds on a real `SetTimer`); the in-harness `task_native` /
`ptask_native` pcode tests and `ptask_dispatch` fan-out test are the compile-time
proxies (pawnruns has no SA-MP `SetTimer`).

## `<timers>`: thin wrappers for on-demand timers

For timers you start and stop at runtime (not fixed declarations), `<timers>`
wraps the host natives with readable names and tagged `Timer:` handles:

```pawn
#include <timers>

new Timer:t = Timer_Repeat("OnTick", 1000);   // every second
Timer_Once("Welcome", 5000);                    // once, after 5s
Timer_RepeatEx("OnHit", 250, "dd", id, dmg);    // repeating, with arguments
Timer_Stop(t);
```

| Function | Does |
|---|---|
| `Timer:Timer_Repeat(const func[], interval)` | `SetTimer(func, interval, true)` |
| `Timer:Timer_Once(const func[], interval)` | `SetTimer(func, interval, false)` |
| `Timer:Timer_RepeatEx(const func[], interval, const format[], ...)` | `SetTimerEx(..., true, ...)`, args forwarded |
| `Timer:Timer_OnceEx(const func[], interval, const format[], ...)` | `SetTimerEx(..., false, ...)`, args forwarded |
| `Timer_Stop(Timer:id)` | `KillTimer(id)` |

The `*Ex` variants forward their argument tail with pawn-x `___` [[Varargs]]. The
wrappers are `stock`s, so `<timers>` (and the `<pawn-x>` umbrella that includes
it) costs nothing until you actually call one.

## When to use what

| Need | Use |
|---|---|
| A fixed repeating timer declared once | `task Name[ms]()` |
| Start/stop timers dynamically at runtime | `<timers>` (`Timer_Repeat` / `Timer_Stop`) |
| Pass arguments to the callback | `Timer_RepeatEx` / `Timer_OnceEx` |
| Wait, then continue with local state intact | [[Async]] (`await Async_Ms(ms)`) |
| Per-player periodic work | `ptask Name[ms](playerid)` (`#include <ptask>`) |

## Compared to y_timers

| y_timers | pawn-x |
|---|---|
| `task Name[ms]()` auto-registered via `@yT_` public-table scan + `#emit` | `task Name[ms]()` auto-registered by compile-time codegen, no scan |
| `defer` / stateful deferred callback | [[Async]] `await Async_Ms(ms)` |
| `ptask` per-player | `ptask Name[ms](playerid)` (native, `#include <ptask>`) |
| runtime scheduling helpers | `<timers>` wrappers |
