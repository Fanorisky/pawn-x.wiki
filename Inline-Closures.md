# Inline Closures

`inline` functions are functions written **inside** another function that can read
and write the enclosing function's locals as a **closure**. pawn-x implements them
natively in the compiler, with no plugin and no runtime code scan. This is the
native replacement for YSI's `y_inline`.

```pawn
ForEach(const arr[], size, Callback:cb)
{
    for (new i = 0; i < size; i++)
        cb(arr[i]);
}

CountFives(const arr[], size)
{
    new count = 0;
    inline IsFive(v) { if (v == 5) count++; }   // captures and mutates `count`
    ForEach(arr, size, using inline IsFive);
    return count;                                // reflects the inline's writes
}
```

Each call to `IsFive` updates `count` in the enclosing frame, so `CountFives`
returns the true tally. That is the whole point of a closure: the inline shares
the outer function's variables.

## The pieces

| Form | Meaning |
|---|---|
| `inline Name(params) { body }` | a nested function; may read and write the enclosing locals |
| `inline const Name(params) { body }` | read-only closure: writing a captured local is a compile error |
| `using inline Name` | an argument value naming the inline plus its captured frame |
| a `Callback:cb` parameter | holds a callback value (one cell) |
| `cb(args)` inside the receiver | calls the callback indirectly |
| `using public Name<sig>` | passes a plain public as a callback (no closure) |

## How it works

The inline body is compiled out of line as a hidden function; the enclosing
function jumps over it. `using inline Name` produces a small record holding the
inline's entry address and the enclosing frame pointer (the **static link**). When
the receiver calls `cb(args)`, the call passes that static link, and the inline
reaches the captured locals through it. Because the link points at the live
enclosing frame, writes go **straight back** to the outer variables. There is no
`Callback_Restore` step to remember, unlike YSI.

No runtime bytecode scan, no `amx_assembly` / `code-parse` submodules, no
`OnCodeInit` pass. It is all compile-time codegen, the same trade pawn-x makes for
hooks and varargs.

## What is supported

- Capturing scalars, and arrays / strings, from the enclosing frame (read and write).
- Return values: `new r = cb(x);` in the receiver reads the inline's `return`.
- Several independent inlines in one function, including inside loops and nested blocks.
- `inline const` for a read-only closure (a write to a captured local is error 022).
- `using public Name<sig>` so a `Callback:` parameter also accepts a plain public.
  The `<sig>` is parsed and ignored; the indirect call is positional, like a
  function pointer.

```pawn
// A public used as a callback, no closure:
forward OnPick(id);
public OnPick(id) { printf("picked %d", id); }

Menu(Callback:cb) { cb(1); cb(2); }
main() { Menu(using public OnPick<i>); }
```

## Limits

- **Synchronous use.** An inline is meant to be called while the enclosing function
  is still on the stack (the visitor / higher-order pattern above). For callbacks
  that fire **later**, after the enclosing function has returned (a timer, a dialog
  response, a database or HTTP result), use [[Async]] / `await` instead: that is
  the pawn-x path for deferred work, and it keeps the coroutine's state alive across
  the wait. A deferred inline whose frame is gone is not supported.
- **By-reference parameters cannot be captured.** A `&ref` parameter's cell holds a
  pointer into a caller frame that the static link cannot resolve, so capturing one
  is rejected with error 098. Read it into a value local before the inline, or pass
  by value.

## Compared to y_inline

| y_inline | pawn-x |
|---|---|
| `inline Name(...) {}` closure | same keyword, native codegen |
| `using inline Name` | same |
| `using public Name<sig>` typed callback | same (signature parsed, not enforced) |
| `Callback_Restore()` to write closures back | not needed (static link writes back live) |
| runtime code scan at `OnCodeInit`, amx_assembly + code-parse + indirection | none: pure compile-time |
| deferred inline callbacks (timers, dialogs) | use [[Async]] / `await` |

See the `inline_*` tests in the repo for runnable examples.
