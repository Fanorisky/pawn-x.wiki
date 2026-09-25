# Async combinators (`Async_All` / `Async_Any`)

This is the equivalent of PawnPlus's `task_all` / `task_any`: fan several
outstanding operations into one coroutine that wakes when they finish. It's pure
library code over the `Async_Resume` seam, so no compiler change and no new opcode.

The building block is a *gate*. A coroutine creates one, kicks off N operations,
and `await`s the gate. Each operation reports its completion with `Async_GateFeed`.

```pawn
Async_All(n)          // -> gate: fire once ALL n feeds arrive; value = SUM of the feeds
Async_Any(n)          // -> gate: fire on the FIRST feed; value = that feed; rest ignored
Async_Wait(g)         // leaf awaitable: park the running coroutine on gate g
Async_GateFeed(g, v)  // report one completion with value v
Async_GateFail(g, e)  // fail the gate fast -> the awaiter faults (see Async Faults)
Async_LastGate()      // id of the gate just created (a pump/test handle)
Async_GateActive()    // gates currently in use (baseline 0)
```

## Wait-for-all, wait-for-any

```pawn
#include <async>

async WaitAll()
{
    new g = Async_All(3);                 // want 3 completions
    new total = await Async_Wait(g);      // park; total = 10 + 20 + 30
    printf("all done total=%d\n", total);
    return total;
}

async WaitAny()
{
    new g = Async_Any(3);                 // whoever's first wins
    new first = await Async_Wait(g);      // park; first = 77
    printf("any done first=%d\n", first);
    return first;
}

main()
{
    Async_Start(WaitAll);
    new gAll = Async_LastGate();
    Async_GateFeed(gAll, 10);
    Async_GateFeed(gAll, 20);
    Async_GateFeed(gAll, 30);             // 3rd feed meets the policy -> wakes WaitAll(60)

    Async_Start(WaitAny);
    new gAny = Async_LastGate();
    Async_GateFeed(gAny, 77);             // first feed -> wakes WaitAny(77)
    Async_GateFeed(gAny, 88);             // ignored, already fired

    printf("active=%d gates=%d\n", Async_ActiveCount(), Async_GateActive());
}
```

```
all done total=60
any done first=77
active=0 gates=0
```

That `active=0 gates=0` at the end is the bit I actually care about. The coroutines
completed and the gates freed themselves, so nothing leaked. A gate releases its
slot the moment its policy is met, *before* it wakes the awaiter, which is also what
keeps it re-entrancy-safe.

## The one rule

`await Async_Wait(g)` has to run *before* any `Async_GateFeed(g, …)`. In normal code
that's automatic: the coroutine creates the gate, kicks off its operations, then
awaits. It only bites you if you feed a gate whose awaiter hasn't parked yet, and in that
case the feed just accumulates against a gate nobody is waiting on, which is a bug
in your wiring rather than something the gate will catch for you.

## `Async_LastGate()` vs holding the id yourself

In the example the "pump" is `main`, and it grabs the gate id with `Async_LastGate()`
right after `Async_Start`. That's a convenience for demos and tests. Real code
usually kicks the operations off *inside* the coroutine (a timer, a DB query, an
HTTP call), and each of those already closes over `g`, so you rarely need
`Async_LastGate()` outside a test harness.

On a live server the feeds come from real events. Point three timers at a gate and
you've got a real "wait for all three". From the host-validation run, `total=33`
came out of two real open.mp timers feeding one `Async_All`:

```pawn
new g_gate;
forward FeedGate(v);
public FeedGate(v) { Async_GateFeed(g_gate, v); }

async WaitBoth()
{
    g_gate = Async_All(2);
    SetTimerEx("FeedGate", 150, false, "i", 11);
    SetTimerEx("FeedGate", 350, false, "i", 22);
    new total = await Async_Wait(g_gate); // parks until both timers fire -> 33
    printf("both timers fired, total=%d\n", total);
    return total;
}
```

See [[Async Host Adapter]] for the timer wiring, and [[Async Faults]] for
`Async_GateFail` when one of the fanned-in operations goes wrong instead of
completing.
