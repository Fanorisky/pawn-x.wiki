# Async host adapter (open.mp) — `async_omp.inc`

`async.inc` gives you the coroutine machinery and the `Async_Resume(token, value)`
seam, but it doesn't know what an event *is*. Under the compiler tests a synthetic
pump calls `Async_Resume` by hand. On a real server you want real events driving it.

`async_omp.inc` is that bridge for open.mp. It's tiny — it wires `Async_Resume` to
`SetTimerEx` — and it's still no-plugin: only the compiler's emitted code plus two
script-side includes.

```pawn
Async_Ms(ms)     // await a one-shot open.mp timer; resumes after ms milliseconds
Async_Ticks(n)   // coarse tick wait (timer resolution)
Async_Self()     // the running coroutine's own stable token
```

```pawn
#include <open.mp>
#include <async_omp>          // pulls in async.inc too

async Countdown()
{
    await Async_Ms(1000);     // suspend on a REAL server timer
    print("one second later");
}

public OnGameModeInit()
{
    Async_Start(Countdown);   // returns immediately; the tick loop resumes it
    return 1;
}
main() {}
```

## `Async_Self()` — why it exists

A coroutine that re-arms a timer several times (a loop of `await Async_Ms`) needs a
stable token to be resumed by. `Async_Self()` gives you the coroutine's own arena
slot. The reason it's a separate thing from `Async_Pending()`: `Async_Pending`/
`Async_Register` mint a *fresh* alias slot each call, which would leak one slot per
loop iteration. `Async_Self()` reuses the one slot the coroutine already owns, so a
periodic task can await forever and still return to baseline. `Async_Ms` uses it
under the hood.

## A periodic task (await in a loop)

```pawn
async LoopTimer()
{
    new sum = 0;
    for (new i = 1; i <= 3; i++)
    {
        await Async_Ms(120);              // re-arm a real timer each iteration
        sum += i;
        printf("[async] loop: iteration %d done, sum=%d", i, sum);
    }
    printf("[async] loop: all iterations done, sum=%d", sum);   // 6
    return sum;
}
```

## Callback-await (resume on some other event)

The seam is generic, so any `public` can resume a coroutine. Stash `Async_Self()`
where your callback can reach it, and call `Async_Resume` (or `Async_ResumeError`,
or `Async_GateFeed`) from there. That's how you'd wait on a dialog response, a DB
query finishing, an HTTP callback — anything with a completion callback.

```pawn
new g_waiter;
forward OnThingDone(value);
public OnThingDone(value) { Async_Resume(g_waiter, value); }

async WaitForThing()
{
    g_waiter = Async_Self();
    StartTheThing();                      // whatever schedules OnThingDone later
    new result = await 0;                 // parks here until OnThingDone fires
    printf("thing done: %d\n", result);
}
```

## Wiring it on the server

Compile with the patched compiler, point the server at it, done — **no plugin**:

```sh
build/pawncc gm.pwn -i<qawno/include> -icompiler/include -ogm.amx
```

```jsonc
// config.json
"pawn": { "main_scripts": ["gm 1"] }
```

## It actually runs (real server log)

This is the headline for me, because "no host adapter" was on the original non-goal
list. This is a real `omp-server` (open.mp 1.5.8, its `Timers.so`) running nine
coroutines parked on real timers, resumed off the tick loop, all from one
`OnGameModeInit`:

```
>>> async host-adapter test: starting coroutines
[async] countdown: start
>>> started; 9 coroutines parked on REAL timers; control returned
[async] loop: iteration 1 done, sum=1
[async] midexpr: a+b survived the timer, r=42
[async] countdown: tick @200ms
[async] loop: iteration 2 done, sum=3
[async] fault: caught err=404 (recovered)
[async] auto-raise: outer caught err=902
[async] array: buf survived the timer, sum=140
[async] combinator: both timers fired, total=33
[async] loop: iteration 3 done, sum=6
[async] loop: all iterations done, sum=6
[async] countdown: tick @400ms (base still 1000)
[async] countdown: DONE
[async] lifetime: active coroutines now = 0 (expect 0)
```

Read the ordering by timer delay (120 → 200 → 250 → 280 → 300 → 350 → 360 → 400 ms)
and it's all correct, interleaved out of one tick loop. Everything from the other
async pages shows up here on real timers: scalars (`base` still 1000 across two
awaits), arrays (`buf` sums to 140), the loop task, [[Async Combinators]] fed by
two timers, [[Async Faults]] both flavours. And `active = 0` at the end — no leak,
even with the re-arming loop.

The full reproduce steps and the annotated log live in the repo at
`experiments/012-native-async/HOST-VALIDATION.md`.

## The honest caveat

`Async_Ticks` is currently a coarse proxy (one "tick" ≈ one millisecond of timer
resolution), not a true per-frame tick — open.mp drives timers off the tick loop
and that's what we hang off. Good enough for waits; don't lean on it for
frame-exact timing.
