# Timers (`<timers>`)

`<timers>` is a **thin, plugin-free wrapper** over the host timer natives
(`SetTimer` / `SetTimerEx` / `KillTimer`, provided by the SA-MP / open.mp
includes). It gives readable names and tagged `Timer:` handles, nothing more.

```pawn
#include <timers>

forward OnTick();
public  OnTick() { /* ... */ }

main()
{
    new Timer:t = Timer_Repeat("OnTick", 1000);   // every second
    Timer_Once("Welcome", 5000);                   // once, after 5s
    Timer_RepeatEx("OnHit", 250, "dd", id, dmg);   // repeating, with arguments
    // ... later ...
    Timer_Stop(t);
}
```

## API

| Function | Does |
|---|---|
| `Timer:Timer_Repeat(const func[], interval)` | `SetTimer(func, interval, true)` |
| `Timer:Timer_Once(const func[], interval)` | `SetTimer(func, interval, false)` |
| `Timer:Timer_RepeatEx(const func[], interval, const format[], ...)` | `SetTimerEx(..., true, ...)`, args forwarded |
| `Timer:Timer_OnceEx(const func[], interval, const format[], ...)` | `SetTimerEx(..., false, ...)`, args forwarded |
| `Timer_Stop(Timer:id)` | `KillTimer(id)` |

The `*Ex` variants forward their argument tail with pawn-x `___` varargs, so the
format string and values reach the callback exactly as `SetTimerEx` expects.

## Why a library, not a keyword

This is the one YSI area pawn-x deliberately does **not** turn into a native
compiler feature.

- YSI `y_timers` (`task` / `ptask` / `defer`) is built on a runtime **public
  table scan** (`@yT_` prefixes) plus `#emit` assembly, to auto-register declared
  timers. A native pawn-x version could replace that with compile-time codegen,
  but the payoff is small: it is only sugar over `SetTimer`, which is an ordinary
  host native everyone already has.
- The genuinely useful parts are **already covered**. Deferred, stateful work
  (a timer whose callback reads locals set before the wait) is exactly what
  [[Async]] does, in a cleaner sequential form: `await Async_Ms(1000)` keeps the
  coroutine's state alive across the wait. Per-player iteration is
  [[Entity Iterators]] (`foreach (new i : Player)`).

So `<timers>` stays a thin wrapper: it removes the `forward` / `public` /
`SetTimer` boilerplate for plain named-callback timers, and points you at
[[Async]] for anything that needs to survive the wait.

## Requirements

The host timer natives must be declared, which they are in any SA-MP / open.mp
script. The wrappers are `stock`s, so `<timers>` (and the `<pawn-x>` umbrella
that includes it) costs nothing until you actually call one.

## Compared to y_timers

| y_timers | pawn-x |
|---|---|
| `task Name[ms]()` auto-registered (public-table scan) | `Timer_Repeat("Name", ms)` explicit |
| `ptask` per-player | `Timer_Repeat` + `foreach (new i : Player)` |
| `defer` / stateful deferred callback | [[Async]] `await Async_Ms(ms)` |
| `#emit` + `@yT_` scan machinery | plain `stock` wrappers, no scan |
