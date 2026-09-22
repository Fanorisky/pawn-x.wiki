# Generators (`iterfunc`)

An `iterfunc` is a function `foreach` can iterate directly — a **lazy generator**
that computes the next value from the current one, storing nothing. It is the
native, zero-alloc answer to YSI's custom iterators (which don't even compile on
the current open.mp toolchain).

## Protocol

A generator takes `cur` as its first parameter plus any loop-invariant args. The
first call receives `cur == ITER_STOP` (the seed) and returns the first value;
each later call returns the next value, or `ITER_STOP` to end.

```pawn
iterfunc stock Count(cur, lo, hi)
{
    if (cur == ITER_STOP) return (lo < hi) ? lo : ITER_STOP;   // first value
    return (cur + 1 < hi) ? cur + 1 : ITER_STOP;               // next / end
}

foreach (new i : Count(0, 10)) { }   // 0..9
```

Extra arguments (`lo`, `hi` above) are evaluated once, at loop entry.

## Ready-made generators (`<iterators>`)

`#include <iterators>` (also pulled in by `#include <pawn-x>`) ships:

```pawn
foreach (new i : Range(0, 10))        { }   // 0 1 2 ... 9
foreach (new i : RangeStep(0, 10, 2)) { }   // 0 2 4 6 8
foreach (new i : Powers(2, 1000))     { }   // 1 2 4 ... < 1000
```

## Notes

- A generator defines its own order, so `Reverse(...)` around a generator is an
  error — reverse the logic inside the generator instead.
- `ITER_STOP` is `cellmin`; return it to end iteration.

Generators are opt-in (`iterfunc` qualifier) and emit no new AMX opcode — the
output runs on an unmodified server.
