# Generators (`iterfunc`)

An `iterfunc` is a function `foreach` can iterate directly: a lazy generator that
computes the next value from the current one, storing nothing. It's the native,
zero-alloc answer to YSI's custom iterators (which don't even compile on the
current open.mp toolchain).

## Protocol

A generator takes `cur` as its first parameter plus any loop-invariant args. The
first call receives `cur == ITER_STOP` (the seed) and returns the first value.
Each later call returns the next value, or `ITER_STOP` to end.

```pawn
iterfunc stock Count(cur, lo, hi)
{
    if (cur == ITER_STOP) return (lo < hi) ? lo : ITER_STOP;   // first value
    return (cur + 1 < hi) ? cur + 1 : ITER_STOP;               // next / end
}

foreach (new i : Count(0, 10)) { }   // 0..9
```

Extra arguments (`lo`, `hi` above) are evaluated once, at loop entry. Nothing is
allocated, and nothing is stored between calls except whatever you thread through
`cur` yourself. That's the whole appeal.

## Ready-made generators (`<iterators>`)

`#include <iterators>` (also pulled in by `#include <pawn-x>`) ships:

```pawn
foreach (new i : Range(0, 10))        { }   // 0 1 2 ... 9
foreach (new i : RangeStep(0, 10, 2)) { }   // 0 2 4 6 8
foreach (new i : Powers(2, 1000))     { }   // 1 2 4 ... < 1000
foreach (new i : Fib(50))             { }   // 1 1 2 3 5 8 13 21 34 (stateful)
```

## Stateful generators (`&acc`)

`cur` only carries the last emitted value. When a generator needs to remember more
than that (Fibonacci needs the value two-back, or an internal counter), give it a
leading reference parameter. It becomes a persistent hidden cell (init 0) threaded
across every call, passed by reference.

```pawn
iterfunc stock Fib(&acc, cur, limit)
{
    if (cur == ITER_STOP) { acc = 0; return 1; }   // first: emit 1, prev = 0
    new nxt = cur + acc;
    if (nxt >= limit) return ITER_STOP;
    acc = cur;                                      // remember current as next "prev"
    return nxt;
}
```

This is YSI's `&iterstate` analogue. One gotcha: `state` is a reserved word, so
name the reference something else, like `acc`.

## Notes

- A generator defines its own order, so wrapping `Reverse(...)` around one is an
  error. Reverse the logic inside the generator instead.
- `ITER_STOP` is `cellmin`; return it to end iteration.
- The `yield` keyword (the `yield return x;` generator form) is off by default and
  is an ordinary identifier until you opt in. `#include <foreach>` turns it on (the
  include emits `#pragma pawnx_yield`); generators are driven by `foreach`, so that
  is the include you already have. A script that never includes `<foreach>` can use
  `yield` as a normal variable or parameter name.

Generators are opt-in (the `iterfunc` qualifier) and emit no new AMX opcode, so
the output runs on an unmodified server.
