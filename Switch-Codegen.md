# Compact Switch (`switch` codegen)

There's an old quirk in Pawn: a `switch` with a range case makes the `.amx`
balloon. `case 0..9999:` on its own turns into a 31 KB blob. pawn-x fixes that in
the compiler, and you don't change a single line of how you write `switch` to get
it.

## Where the bloat comes from

Stock Pawn compiles a `switch` into an `OP_SWITCH` instruction plus a case table
of `(value, address)` records. That part is fine for a handful of discrete cases.
The problem is ranges. A `case a..b:` clause gets expanded into one table record
*per value*, even though every one of them jumps to the same body. So this:

```pawn
switch (x)
{
    case 0..9999: Big();
    default:      Other();
}
```

emits **10 000** table records. One range clause, ~31 KB of `.amx`, plus every
record gets relocated when the script loads. Write a few of those (a big command
dispatcher, a wide id range) and the file size gets silly.

## What pawn-x does instead

A range is really just "is `x` between `lo` and `hi`?". So pawn-x emits exactly
that: one inline bounds-check per range, instead of a table record per value. The
leftover single values still go through the normal `OP_SWITCH` table, which is
already lean and binary-searched.

Same switch as above, compiled with pawn-x:

| switch | stock Pawn | pawn-x |
|---|---|---|
| `case 0..9999:` | 31 856 B | **119 B** (about 267× smaller) |
| a plain 2-case switch | 121 B | 124 B (+3 B, one extra jump) |

You write `switch`/`case` exactly the way you always have. Ranges, negative
ranges, discrete values, `default`, all unchanged:

```pawn
switch (Classify(x))
{
    case -1000..-1: Negative();   // signed ranges are fine
    case 0..9999:   Big();        // one bounds-check, not 10 000 records
    case 40000:     Lone();       // discrete values keep using the lean table
    default:        Other();
}
```

## It still runs everywhere

This is pure codegen with the opcodes that already exist (`const.alt`, `jsless`,
`jsgrtr`, `jump`, and `switch` for the discrete leftovers). No new opcode, no
runtime support, no interpreter patch. The `.amx` runs on any AMX host, open.mp or
SA-MP, exactly like before, it's just smaller.

Nothing about the language changes either. Duplicate and overlapping cases are
still caught (`case 0..9: case 5:` is still `error 040`), and the "did you handle
every enum value" check still works. The compiler expands ranges internally to run
those checks, then coalesces them away when it emits the code. Only the output
shrinks.

## How it works, if you're curious

After evaluating the switch value, the compiler jumps over the case bodies to a
dispatch block at the bottom (the value survives in `PRI` across a jump). That
block walks the cases in order: for each range it emits `const.alt lo; jsless
skip; const.alt hi; jsgrtr skip; jump body` (signed compares, `PRI` untouched), and
for the single values it emits a normal `OP_SWITCH`. If a switch is all ranges and
no singles, there's no table at all, just the checks and a jump to `default`.

## What's not done yet

Very dense integer switches (hundreds of contiguous individual cases) could go one
step further, to an O(1) indexed jump table via `jump.pri`. That's feasible on this
VM (`jump.pri` treats the register as a code offset, so a table of compile-time
offsets needs no relocation) but it's a separate piece of work and isn't in yet.
For now the range fix already covers the case that actually hurt.

## Proof

Measured and validated on a live open.mp 1.5.8 server, see
`experiments/013-switch-codegen/RESULT.md` in the repo. Compiler tests:
`switch_range`, `switch_range_overlap`, `gh_96`.
