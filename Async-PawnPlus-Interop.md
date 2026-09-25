# Async + PawnPlus interop

Two questions people ask once they see both exist: can they run side by side, and
can I put both in one script? Yes and yes. This page is the how, plus the one gotcha
and the compiler change that made it possible.

## They coexist on one server

pawn-x native async needs no plugin; PawnPlus is a plugin. Load PawnPlus.so and run
a native-async gamemode and they don't touch each other — one's compiler-emitted
code, the other's a runtime plugin, totally independent subsystems. Verified: a full
native-async gamemode (combinators, faults, arrays, loops, mid-expression) ran to
completion with PawnPlus v1.5.3 loaded, no interference.

## Both in one `.amx`

Here's the fun one. Because pawn-x can now parse `PawnPlus.inc` (see the keyword
section below), a single `.amx` compiled by `build/pawncc` can use **native async**
(the `async`/`await` keywords) *and* **PawnPlus** (its `task_*` / `wait_ms` natives)
at the same time.

```pawn
#include <open.mp>
#include <async_omp>      // pawn-x NATIVE async (keyword await/async) — no plugin
#include <PawnPlus>       // PawnPlus natives; do NOT #define PP_SYNTAX

async NX()               // pawn-x coroutine
{
    print("[native]  start (pawn-x coroutine, no plugin)");
    await Async_Ms(200);
    new buf[8];
    for (new i = 0; i < 8; i++) buf[i] = i * i;
    await Async_Ms(200);
    new s = 0;
    for (new j = 0; j < 8; j++) s += buf[j];
    printf("[native]  done: local array survived, sum=%d", s);
    return 0;
}

public OnGameModeInit()
{
    Async_Start(NX);                                 // native side
    wait_ms(150);                                    // PawnPlus side (plugin drives it)
    print("[pawnplus] resumed after 150ms (wait_ms native)");
    new buf[8];
    for (new i = 0; i < 8; i++) buf[i] = i * i;
    wait_ms(150);
    new s = 0;
    for (new j = 0; j < 8; j++) s += buf[j];
    printf("[pawnplus] done: local array survived, sum=%d", s);
    return 1;
}
main() {}
```

Compiled with `build/pawncc` (native side needs the patched compiler),
`legacy_plugins: ["PawnPlus.so"]` on the server, and it runs both:

```
>>> ONE .amx: pawn-x native async + PawnPlus, compiled by build/pawncc
[native]  start (pawn-x coroutine, no plugin)
[pawnplus] resumed after 150ms (wait_ms native)
[pawnplus] done: local array survived, sum=140
[native]  done: local array survived, sum=140
```

Two async systems, one script, one process, interleaved. Which makes this a decent
way to A/B them: put the identical task in both styles and watch them run next to
each other (both hit `sum=140` above — native with no plugin lifting only live
locals, PawnPlus snapshotting the whole frame via the plugin).

## The one gotcha: don't `#define PP_SYNTAX`

PawnPlus's pretty syntax (`async Task:`, `await task_ms(…)`, `yield`) is a set of
**preprocessor macros**, and they're gated behind `#define PP_SYNTAX`. Turn them on
and PawnPlus's `await`/`yield`/`async` macros expand *every* one of those tokens
before the lexer sees it — which shreds pawn-x's `async`/`await` keywords.

So in a combined file: leave `PP_SYNTAX` off and drive PawnPlus through its raw
natives — `wait_ms()`, `task_new()`, `task_await(t)`, `task_yield(x)`, `task_ms()`.
A little less sugary than PawnPlus's macro form, but fully functional. pawn-x keeps
its keywords; PawnPlus works via natives. (If you want PawnPlus's macro sugar, put
that code in its *own* `.amx` — see the coexistence section.)

## Why pawn-x couldn't compile PawnPlus before: context-sensitive keywords

This deserves its own note, because it's a general interop fix, not a PawnPlus
special-case.

pawn-x reserves `async`, `await`, `yield`, `hook`, `iterfunc`, `foreach` as
keywords. PawnPlus.inc has a native prototype `native pp_hook_strlen(bool:hook)` —
it uses `hook` as a **parameter name**. The old lexer always tokenized `hook` as the
keyword, so that line (and the include) refused to compile. Just two lines, but they
blocked the whole file.

The fix makes those keywords **soft**: they're keywords only in their own
statement/expression positions. In a name position — after a tag (`bool:hook`),
after `new`/`static`/`stock`/`public`/`forward`/`native`/`const`/`operator`, or
after `.` — they parse as ordinary identifiers. So pawn-x can compile third-party
includes that happen to use those words as names, and its own keywords still work.

```pawn
// keyword words as tagged parameter names — compiles fine now:
native dummy(bool:hook, bool:async, bool:iterfunc);

async Work()                       // "async"/"await" still keywords
{
    new base = 7;
    new s;
retry:                             // a label...
    s = await AddScore(base, 1);   // ...and "await" after it is STILL a keyword
    printf("s=%d base=%d\n", s, base);
    return s;
}
```

There's a deliberate split in there worth knowing: `hook`/`async`/`iterfunc` are
declaration-only, so they downgrade to identifiers even after a tag or a label
(they can't be a keyword there anyway). `await`/`yield`/`foreach` *can* legitimately
follow a label or a tag override (`retry: await …`, `Float:await …`), so they only
downgrade after the unambiguous declaration specifiers. That split is what keeps
`retry: await …` working while still letting `bool:hook` through.

## The small remaining limit

Using one of those keyword words as a **bare operand mid-expression** — say a
variable literally named `hook` in `printf("%d", hook)` — still parses as the
keyword. Rare, and not something third-party include *prototypes* ever need (they
use these words as parameter/field names in declarations, which is covered). If you
control the code, just don't name a variable `hook`.
