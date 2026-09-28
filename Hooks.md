# Hooks (`hook`)

The `hook` keyword lets one compilation unit declare many handlers for one
callback. The compiler synthesises a single `public Name(...)` dispatcher that
chains them. It's the replacement for `y_hooks`' compile-time layer, minus the
`y_unique` boilerplate between bodies and minus the runtime bytecode rewriting.

```pawn
#include <hook>   // (or <pawn-x>)

hook OnPlayerConnect(playerid)
{
    // handler A
    return HOOK_CONTINUE;
}

hook OnPlayerConnect(playerid)
{
    // handler B, no boilerplate needed between bodies
    return HOOK_CONTINUE;
}
```

Calling `OnPlayerConnect(id)` (or the host firing it) runs both, in order. No
magic. The compiler just glued the two bodies into one dispatcher and left you a
normal-looking public to call.

## Chain control (return values)

| return | meaning |
|---|---|
| `HOOK_CONTINUE` (1) | run the next hook; chain result so far = 1 |
| `HOOK_CONTINUE_0` (0) | run the next hook; chain result so far = 0 |
| `HOOK_STOP` (-1) | stop the chain; the callback returns 0 |
| `HOOK_STOP_1` (-2) | stop the chain; the callback returns 1 |

(Same values as YSI's `Y_HOOKS_*`, just shorter names.)

## Priority (`hook:N`)

Hooks run in source order by default. Prefix a priority to override that without
leaning on include order. It's pawn-x's answer to YSI's `PRE_HOOK`/`CHAIN_ORDER`:

```pawn
hook:100 OnFoo(a) { ... }   // higher priority runs earlier
hook OnFoo(a)     { ... }   // default 0
hook:-5 OnFoo(a)  { ... }   // runs later
```

Higher priority runs first; equal priority keeps source order. The dispatcher is
stable-sorted at compile time, identically in both passes. No scan, no opcode.

## Return combining (`hook default`)

The chain's return is the hook returns combined. The seed and the operator both
come from `hook default`: the default is 0 unless you set it, which ORs the
returns, so the callback returns 1 if any hook returns 1 (a command claimed by
one handler among many). Set a default of 1 to AND them instead, so the callback
returns 1 only if every hook agrees (YSI's confirm callbacks):

```pawn
hook default OnPlayerCommandText = 0;   // OR, also the implicit default

hook OnPlayerCommandText(playerid, cmd[])
{
    if (isMine(cmd)) { /* ... */ return HOOK_CONTINUE; }   // claim it, OR gives 1
    return HOOK_CONTINUE_0;                                 // not mine, chain stays 0
}
```

A hook returns `HOOK_CONTINUE` (1) to claim or `HOOK_CONTINUE_0` (0) to pass, and
those are OR'd (or AND'd) down the chain. `HOOK_STOP` / `HOOK_STOP_1` end the
chain immediately with 0 / 1 and skip the rest, the escape hatch when a hook must
force the final result.

## Compared to YSI

Two hook behaviors differ from YSI on purpose (see [[Migration from YSI]] for
the reasoning and the rest):

- **Default return is 0, not 1.** A chain with no `hook default` seeds at 0 and
  ORs the returns, like YSI's default-0 case. Set `hook default Cb = 1;` where
  YSI relied on the implicit 1, which also switches the chain to AND.
- **Priority is higher-first, the opposite of YSI's `@N`.** Invert the numbers
  when porting `hook Foo@N` to `hook:N Foo`.

## Notes

- All hooks of one callback must share an argument *shape* (class + dims per
  position). A mismatch is a compile error.
- `hook Name(...)` also makes `Name(...)` directly callable even if nothing else
  declared it.
- Cross-`.amx` chaining is handled by the host (open.mp `CallInSides`).
- To add/remove/replace handlers at runtime, see [[Runtime Hooks]].
