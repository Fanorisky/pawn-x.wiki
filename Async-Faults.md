# Async faults (`Async_ResumeError` / `Async_Fail`)

This is the equivalent of PawnPlus's `task_set_error`: an operation can come back a
*failure* instead of a value, and the coroutine can react to it. There are two
flavours. A leaf await checks a fault right after it resumes, and an inner coroutine
can *raise* a fault up to its awaiter.

```pawn
Async_ResumeError(token, err)  // resume the parked coroutine reporting FAILURE (err)
Async_Failed()                 // nonzero iff the await you just resumed from failed
Async_Error()                  // the error code
Async_Fail(err)                // inside a body: mark THIS coroutine's return as a fault (then `return`)
Async_GateFail(gate, err)      // fail a combinator gate fast (the awaiter faults)
```

## Leaf model: check right after the await

`Async_Failed()` / `Async_Error()` are only meaningful in the run *immediately*
after the await. Check them there, before you do anything else async.

```pawn
#include <async>

async DoOp()
{
    new v = await 0;                      // host resumes us by our start token
    if (Async_Failed())
    {
        printf("op FAILED err=%d\n", Async_Error());
        return -1;
    }
    printf("op ok v=%d\n", v);
    return v;
}

main()
{
    new t1 = Async_Start(DoOp);
    Async_ResumeError(t1, 42);            // -> op FAILED err=42

    new t2 = Async_Start(DoOp);
    Async_Resume(t2, 99);                 // -> op ok v=99  (no stale error)
}
```

```
op FAILED err=42
op ok v=99
```

The `t2` line matters as much as the `t1` line: a clean resume reports
`Async_Failed() == 0`. The fault flag doesn't linger from a previous coroutine's
failure. (Getting that right was fussier than it looks. A composed inner that
handled a leaf fault and then returned normally used to leave a stale `1` behind for
its awaiter to trip on. It doesn't anymore.)

## Failing a gate

If one of the operations you fanned into a gate fails instead of completing, fail
the whole gate. It fires fast and the awaiter faults through the same channel:

```pawn
async DoAll()
{
    new g = Async_All(2);
    new total = await Async_Wait(g);
    if (Async_Failed()) { printf("all FAILED err=%d\n", Async_Error()); return -1; }
    printf("all ok total=%d\n", total);
    return total;
}
// ...
Async_GateFeed(g, 10);                    // one success...
Async_GateFail(g, 7);                     // ...then a failure -> "all FAILED err=7"
```

## Auto-raise up a composed chain

The leaf model needs each level to check and re-signal by hand. `Async_Fail(err)`
skips that. Call it inside an inner `async` fn, `return`, and the awaiting
`await asyncFn()` observes the fault *automatically*, with no manual re-check at
every level.

```pawn
async Inner()
{
    new x = await Async_Pending();        // completed normally with 300
    Async_Fail(x + 1);                    // but Inner decides to fail its awaiter
    return -1;                            // return -> raises 301 into Outer
}

async Outer()
{
    new r = await Inner();                // composed: Inner raised -> this await faults
    if (Async_Failed())
    {
        printf("outer caught auto-raised err=%d\n", Async_Error());   // 301
        return 0;
    }
    printf("outer got r=%d\n", r);
    return r;
}

main()
{
    Async_Start(Outer);
    Async_Resume(g_asyncPending, 300);    // complete Inner's leaf normally
}
```

```
outer caught auto-raised err=301
```

Notice Inner's own leaf await completed *fine* (300). Recovering from that and then
choosing to fail the awaiter are two separate decisions, which is the point.
`Async_Fail` is an explicit "propagate this up," not an accident.

## What's not here

*Implicit* auto-raise. If an inner ignores a leaf fault and just returns, that does
*not* bubble up on its own; you have to call `Async_Fail(err)`. A normally-returning
inner (including one that recovered) always hands its awaiter a clean channel.
PawnPlus's exception-style propagation is more automatic here; this is the
deliberate, explicit version.
