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

## Default return (`hook default`)

By default the callback returns the last hook's chain value. Sometimes you want a
forced fall-through default instead, which is YSI's `HOOK_RET` (say a command
callback that must default to 0 unless a hook claims it). Declare it:

```pawn
hook default OnPlayerCommandText = 0;

hook OnPlayerCommandText(playerid, cmd[])
{
    if (isMine(cmd)) { /* ... */ return HOOK_STOP_1; }   // claim it -> return 1
    return HOOK_CONTINUE;                                 // else fall through to 0
}
```

If no hook stops the chain, it returns the declared default instead of the
CONTINUE value.

## Compared to YSI

Three hook behaviors differ from YSI on purpose (see [[Migration from YSI]] for
the reasoning and the rest):

- **Default return is 0, not 1.** A chain that returns nothing defaults to 0
  (Pawn's natural default). Set `hook default Cb = 1;` where YSI relied on the
  implicit 1.
- **The chain returns its last value, not an OR/AND of every hook.** To claim a
  result and end the chain, return `HOOK_STOP_1` or `HOOK_STOP`.
- **Priority is higher-first, the opposite of YSI's `@N`.** Invert the numbers
  when porting `hook Foo@N` to `hook:N Foo`.

## Notes

- All hooks of one callback must share an argument *shape* (class + dims per
  position). A mismatch is a compile error.
- `hook Name(...)` also makes `Name(...)` directly callable even if nothing else
  declared it.
- Cross-`.amx` chaining is handled by the host (open.mp `CallInSides`).
- To add/remove/replace handlers at runtime, see [[Runtime Hooks]].
