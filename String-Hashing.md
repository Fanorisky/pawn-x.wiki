# String Hashing (`hash()`)

`hash()` turns a string into a number at **compile time**, so it can be used
where only a constant is allowed, above all in a `switch`. It is the native
pawn-x replacement for YSI's `y_stringhash` (`_H<>` / `YHash`), done in the
compiler with no macros and no plugin.

```pawn
#include <hash>

Classify(const s[])
{
    switch (hash(s))                 // runtime hash of a variable
    {
        case hash("gun"):    return 1;   // folded to a constant at compile time
        case hash("health"): return 2;
        case hash("car"):    return 3;
    }
    return 0;
}
```

One spelling, `hash(...)`, does both jobs. The compiler decides by the argument.

## Two forms, one name

| Call | Argument | What happens |
|---|---|---|
| `hash("gun")` | a string **literal** | folded to a compile-time constant (`iCONSTEXPR`). Usable in `case`, `const`, array sizes, anywhere a constant is. Needs no include. |
| `hash(params)` | any other expression (a variable / array) | lowered to a call to the plugin-free runtime stock `hash_rt` in `<hash>`. |

Both use the **same** hash, so a folded `case` label and a runtime `switch`
value always agree:

```pawn
new r[] = "gun";
hash(r) == hash("gun")   // true: runtime value == compile-time value
```

## The algorithm

Forward [djb2](http://www.cse.yorku.ca/~oz/hash.html) ("Bernstein"):

```
h = 5381
for each character c until the terminator:
    h = h * 33 + c        // 32-bit wrap
```

The compile-time fold accumulates in a 32-bit-masked value and reinterprets the
result as a cell; the runtime stock relies on natural cell wrap. The two are
identical bit for bit, even for a string long enough to overflow 32 bits.

`hash("")` is `5381`. Hashing is **case-sensitive** (`hash("Gun") != hash("gun")`).

## Better than `_H<>`

YSI computes `_H<gun>` with recursive preprocessor macros. That is why the
string is a bareword with no quotes, why only `a-z A-Z 0-9 _` and space are
allowed, and why long strings are slow to compile. The native fold reads the
string literal directly, so:

- **Any byte** is allowed in the literal, not just YSI's restricted set.
- It costs **one pass**, not a recursion per character.
- The value is a genuine constant, so `switch` codegen (including pawn-x's
  compact [[Switch Codegen]]) applies with nothing special to do.

## `hash` as a name

`hash` is a soft keyword: it is the intrinsic **only in call position**
(directly followed by `(`). Everywhere else it is an ordinary identifier, so
`new hash;` and `hash = 5;` still work. A function literally named `hash` is the
one collision (as with the `foreach` / `hook` keywords); rename it.

## Errors

| Situation | Result |
|---|---|
| `hash(var)` without `#include <hash>` | `error 017` (undefined symbol `hash_rt`): add the include |
| `hash("a", b)` (more than one operand) | `error 001` (expected `)`): `hash()` takes exactly one operand |
| `hash()` (no operand) | parse error |

## Comparison to y_stringhash

| y_stringhash | pawn-x `hash()` |
|---|---|
| `_H<gun>` bareword macro | `hash("gun")` normal string literal |
| recursive preprocessor fold | compiler fold, one pass |
| charset `a-z A-Z 0-9 _` + space | any byte |
| reverse Bernstein (macro-order artifact) | forward djb2 |
| `YHash()` / `Bernstein()` runtime | `hash(expr)`, plugin-free `stock` |
| separate compile-time and runtime spellings | one `hash()` |

See the `stringhash_*` tests in the repo for runnable examples.
