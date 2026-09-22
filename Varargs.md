# Varargs (`___`)

`___` is a compiler keyword that forwards a function's variadic tail (`...`) into
another function or native — the thing plain Pawn cannot do and YSI's `y_va`
works around with macros. No include needed.

```pawn
Log(const fmt[], ...)              { printf(fmt, ___); }         // forward all
After(a, b, const fmt[], ...)      { printf(fmt, ___); }         // forward after fixed args
Build(dst[], size, const f[], ...) { format(dst, size, f, ___); }
Nested(const fmt[], ...)           { Log(fmt, ___); }            // forward through layers
```

## `___(N)` — forward from a position

`___(N)` forwards starting at the N-th (0-based) variable argument; bare `___`
forwards all of them.

```pawn
Skip(a, b, const fmt[], ...) { printf(fmt, ___(0)); }   // 0 = first variadic arg
```

## Building and returning a string (y_va's `va_return`)

There is no separate "materialize" native — you format into a local buffer and
return it, because `___` already forwards into `format`/`strformat`:

```pawn
Fmt(const fmt[], ...) { new s[96]; format(s, sizeof s, fmt, ___); return s; }

new msg[96];
strcat(msg, Fmt("Hi %d %s", 5, "there"));
```

## vs YSI

| `y_va` | pawn-x |
|---|---|
| `f(const fmt[], va_args<>)` | `f(const fmt[], ...)` |
| `va_printf(fmt, va_start<1>)` | `printf(fmt, ___)` |
| `va_format(dst, size, fmt, va_start<3>)` | `format(dst, size, fmt, ___)` |
| `va_return(fmt, va_start<3>)` | format into a local, `return` it |

`___` is exactly the primitive YSI's `va_start` is defined as (`#define va_start<%0> ___(%0)`)
— pawn-x provides it natively instead of via macro. See [[Migration from YSI]].
