# Async / await (`async`)

> **Status: shipped** (merged to main). Everything on this page and its sub-pages
> was compiled with the patched `build/pawncc` and run on a real `omp-server`. The
> outputs you see are copied from actual server logs, not made up.

> **Opt-in.** `async` and `await` are off by default. Without the opt-in they are
> ordinary identifiers, so a variable or parameter may be named `async` or `await`.
> `#include <async>` turns the keywords on (the include emits `#pragma pawnx_async`).
> A script that never includes `<async>` keeps both as plain identifiers. See
> [[Async vs PawnPlus]] for why the default is off.

An `async` function is a coroutine. It runs, hits an `await`, hands control back to
whoever called it, and resumes later right where it stopped, with every local still
intact, once the thing it waited on completes.

```pawn
#include <async>

AddScore(a, b) { return a + b; }         // stand-in for "some operation"

async GetScore(playerid)
{
    new base = 100;                       // a local...
    new s = await AddScore(playerid, base);
    printf("score=%d\n", s + base);       // ...still 100 here, after the suspend
}

main()
{
    new t = Async_Start(GetScore, 7);     // runs to the await, then returns here
    printf("(started; suspended at await, control returned)\n");
    Async_Resume(t, AddScore(7, 100));    // a pump/timer completes it -> 207
}
```

```
(started; suspended at await, control returned)
score=207
```

The `(started; …)` line prints *before* `score=207`. That's the whole point.
`Async_Start` came back to `main` while `GetScore` was parked mid-flight, and the
later `Async_Resume` dropped us back in with `s = 107` and `base` still holding 100.

## How it actually works

No plugin. No new AMX opcode. The compiler reuses the same coroutine engine that
drives [[Generators]] (`iterfunc`/`yield`).

Here's the part I found genuinely neat once it clicked. A normal local lives on the
stack, and the stack frame is gone the moment you suspend, so most coroutine
implementations copy the whole frame (or the whole machine) somewhere safe and copy
it back. PawnPlus does exactly that: `memcpy` the stack and heap on every suspend.

pawn-x doesn't copy anything. An `async` function's locals get *lifted* into a
per-coroutine block `B` that lives in the data segment, not on the stack. Scalars,
1-D and multi-dimensional arrays, strings, they all live in `B` for the whole life
of the coroutine. So when you suspend there's nothing to save, because the data
never sat on the stack in the first place. Resume just reloads a pointer and jumps
back in.

That block comes from a size-classed arena (8 / 32 / 128 / 512 cells, all tunable
with `#define ASYNC_C0..C3_CELLS`). A coroutine gets the smallest class its block
fits in. If a coroutine's block is bigger than the largest class, `Async_Start`
cleanly returns token `0` and *doesn't* start it. No corruption, it just refuses.

Suspend goes through the shared `@yield.emit` helper (saves the resume point,
unwinds the frame). Resume is a `call.pri` back into the body by token. [[Architecture]]
has the gory version if you want it.

## The core API

```pawn
Async_Start(Fn, args...)  // -> token; run Fn to its first await, return the token (0 = didn't start)
Async_Resume(token, val)  // deliver val into the parked await and resume; frees the slot on completion
Async_ActiveCount()       // how many coroutines are allocated right now (baseline 0)
```

`Async_Resume` is the *seam*. In the compiler tests it's driven by a synthetic pump
(just calling it by hand). On a live server you want a real event source calling it,
which is what [[Async Host Adapter]] wires up (`await Async_Ms(1000)` on an open.mp
timer). Resuming a stale or already-finished token is a safe no-op, so you don't
have to be paranoid about double-resumes.

Two lifetime helpers you'll meet in the examples:

- `Async_Pending()`. Call it inside a body as `new v = await Async_Pending();`. It
  registers the *running* coroutine and hands you its token, so an outside event can
  `Async_Resume(that_token, v)` later. Use it when the coroutine is an inner of a
  composition and doesn't own the token `Async_Start` returned.
- A plain top-level coroutine can just `await 0` and be resumed by the token
  `Async_Start` gave you.

## Composition: `await asyncFn()`

Await another `async` function directly and they chain. The inner starts, the outer
parks, and when the inner `return`s its value goes *straight* into the outer and
wakes it. No manual plumbing.

```pawn
async Inner(x)
{
    new bump = await Async_Pending();     // parked; someone resumes it later
    return x + bump;                      // return-to-awaiter: this wakes Outer
}

async Outer()
{
    new r = await Inner(40);              // start Inner, park until it returns
    printf("outer got=%d\n", r);          // 40 + 222 = 262
}
```

## What survives an await

| Local kind | Survives? |
|---|---|
| Scalars | ✅ |
| 1-D arrays / strings | ✅ (lifted into `B`) |
| Multi-dimensional arrays | ✅ (data + indirection vector lifted) |
| A leaf `await` inside a `for`/`while`/`do` loop | ✅ (see the loop note below) |
| `await` mid-expression, `p + await F()` | ✅ (operand spill) |
| Array / `&`reference **parameters** across an await | ❌ error 268 (they point into the caller's frame) |

Strings are just arrays, so this works and reads back byte-for-byte:

```pawn
async Greet(id)
{
    new name[16];
    strcopy(name, "player-");             // built before the await
    new got = await 0;
    printf("%s%d got=%d\n", name, id, got);   // name still "player-"
}
```

## Loops and mid-expression awaits

Both work, with one carve-out each. A *leaf* await (`await 0`, `await Async_Ms(…)`,
`await Async_Pending()`) is fine inside a loop, and the loop counter/accumulator
survive:

```pawn
async SumLoop()
{
    new total = 0;
    for (new i = 0; i < 3; i++)
        total += await 0;                 // resumed 3x -> total = 60
    printf("total=%d\n", total);
}
```

An await can also sit inside a bigger expression. The live operand temporaries get
spilled into `B` and restored on resume:

```pawn
new r = p + q + await F();                // p and q survive the suspend
```

Two things *don't* work here, both by design, and both a clean compile error rather
than a silent miscompile:

- A *composed* `await asyncFn()` inside a loop, error 269. (A leaf await in a loop is
  fine; it's specifically the compose path's hidden cells that don't survive the
  loop back-edge.)
- A leaf await used as a *non-final* call argument, e.g. `foo(await X(), y)`, error
  099. Pawn pushes call arguments in reverse, so `y` is already on the stack when the
  await suspends, and the spill bound can't see it.

Both have the same one-line fix: pull the await out into its own statement.

```pawn
new v = await asyncFn();  foo(v, y);      // instead of foo(await asyncFn(), y)
```

## Task management

Beyond starting and awaiting, a task can be kept, cancelled, bound to a completion
callback, or timed out. This is the PawnPlus `task_*` surface, native.

```pawn
new t = Async_Start(Work, arg);
Async_Keep(t);                    // do not free on completion; keep the result
// ... later, after it completes ...
if (Async_Done(t))
    printf("result = %d", Async_Result(t));
Async_Release(t);                 // free the kept task
```

- **Keep a result** (`task_keep`): `Async_Keep(token)` stops the task being freed
  when it completes; `Async_Result` / `Async_HasResult` / `Async_Done` read it, and
  `Async_Release` (alias `Async_Reset`) frees it. Without `Async_Keep`, a task frees
  itself on completion.
- **Cancel / kill** (`task_delete`): `Async_Cancel(token)` resumes a parked task
  through the fault channel so its body sees `Async_Cancelled()`, cleans up, and
  returns. `Async_Kill(token)` tears it down immediately without running the body.
- **Completion callback** (`task_bind`): `Async_Bind(token, "OnDone")` fires public
  `OnDone(token, result)` when the task completes; `Async_Detach` unbinds. (Host
  dispatch uses `CallLocalFunction`, compiled under `ASYNC_HOST_CALLBACKS`.)
- **Timeout** (`task_set_error_ms`): `Async_TimeoutGate(gate, ms)` fails an
  `Async_Any` gate after `ms`, so whichever of the real op or the timeout arrives
  first wins (race-free); `Async_Timeout(token, ms)` faults a task directly.
- **Implicit fault auto-raise:** a leaf fault an inner coroutine never inspects is
  auto-raised into its awaiter instead of dropping silently. See [[Async Faults]].

## The rest

- Multiple parked coroutines, fan-in, "wait for all/any": [[Async Combinators]]
- Errors, recovering, propagating failures: [[Async Faults]]
- Real timers and callbacks on open.mp: [[Async Host Adapter]]
- How this stacks up against PawnPlus: [[Async vs PawnPlus]]
- Running native async *and* PawnPlus in one script: [[Async PawnPlus Interop]]

## Errors you might hit

| Error | When |
|---|---|
| 265 | `await` outside an `async` function (incl. inside a non-async helper the coroutine calls) |
| 267 | `foreach` over an `async` function |
| 268 | array / `&`reference parameter carried across an `await` |
| 269 | composed `await asyncFn()` inside a loop |
| 099 | `await` inside a `foreach`; composed await mid-expression; leaf await as a non-final call arg |

## Roadmap / non-goals

Being honest about the edges, because the gap list matters more than the feature
list:

- **Suspending inside a nested non-async helper.** Needs a full stack snapshot,
  which is the architecture we deliberately didn't take. Make the helper `async` and
  compose instead.
- **Real OS threads** (PawnPlus `threaded` blocks). Out of scope; this is a
  single-threaded coroutine model.
- **Cross-`.amx` await**, **multi-result binding** (`await X() -> (a, b)`). Not done.
- **JIT compatibility.** Unverified. It leans on `sctrl 4/6`; proven on the open.mp
  interpreter, untested under the AMX JIT.
