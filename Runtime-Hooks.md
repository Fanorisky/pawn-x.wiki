# Runtime Hooks (`dynhook`)

The compiler [[Hooks]] keyword fixes a chain at compile time. `dynhook` is the
**companion plugin** that adds what a compiler cannot: add / remove / replace hook
handlers **while the server runs**, and transparently intercept built-in
callbacks. YSI has no runtime equivalent at all.

Requires the `dynhook` plugin loaded (see [[Getting Started]]).
`#include <dynhook>` (or `<pawn-x>`) for the natives.

## Custom named events

Register handlers by public name and dispatch explicitly:

```pawn
forward OnScore(id, pts);
public  OnScore(id, pts) { printf("scored %d", pts); return 1; }

dynhook_add("score", "OnScore");            // append -> new count
dynhook_call("score", "ii", playerid, 10);  // dispatch: fmt i/d/f = cell, s = string
dynhook_remove("score", "OnScore");         // 1 if removed
dynhook_replace("score", "OnScore", "OnScore2");
dynhook_clear("score");                      // drop the chain
dynhook_count("score");                      // handlers registered
```

`dynhook_call` snapshots the chain, so a handler may safely mutate its own event.

## Transparent interception of a real callback

Mark a callback and its runtime chain fires automatically whenever the host runs
it — no explicit `dynhook_call`, and the callback body wires nothing:

```pawn
dynhook_intercept("OnPlayerDeath");
dynhook_add("OnPlayerDeath", "MyDeathHandler");   // now fires on every death
dynhook_remove("OnPlayerDeath", "MyDeathHandler"); // stop, live
```

Handlers run as a **pre-hook** with full chain control — a handler returning
`HOOK_STOP` cancels the original callback (and sets its return value), matching
the compiler `hook` constants.

## How it works (portable)

`dynhook` inline-hooks the real `amx_Exec` via **subhook** (the crashdetect /
sampgdk technique) — no open.mp SDK, so it works on **both** SA-MP `samp03svr`
and open.mp. Chains live in C++; dispatch is plain `amx_FindPublic` + `amx_Exec`,
**no bytecode scanning**. See [[Architecture]] and [[Portability]].

## Notes

- Handlers resolve in the same `.amx` that fired the callback.
- `subhook` hooks `amx_Exec` process-wide; coexistence with other plugins that
  also hook `amx_Exec` (crashdetect, YSF) is the usual SA-MP caveat.
