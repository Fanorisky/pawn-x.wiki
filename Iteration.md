# Iteration (`foreach` + `set*`)

pawn-x turns a plain script array into a sorted set and walks it with the
`foreach` keyword. That's the replacement for YSI's `y_iterate`/`y_foreach`. The
`set*` operations are natives (they come from the `iterset` companion plugin on
the server; the in-tree test runtime registers them too).

```pawn
new s[64];              // holds up to 63 values (slot 0 is the count)

setadd(s, 7);           // insert (sorted, deduped) -> 1 added / 0 already present
setremove(s, 3);        // remove -> 1/0
sethas(s, 7);           // membership -> 1/0
setlen(s);              // count
setfree(s);             // smallest non-negative int NOT in the set
setalloc(s);            // setfree + setadd in one call -> the allocated id
setrandom(s);           // a uniformly random member, or -1 if empty
setget(s, 0);           // value at 0-based ascending position, or -1
setinit(s);             // reset to empty

foreach (new v : s) { }             // ascending
foreach (new v : Reverse(s)) { }    // descending
```

## Break, continue, safe removal

`break`/`continue` work as normal, and here's a nice one: it's safe to remove the
current element mid-iteration. YSI can't do that. (Removing the current element is exactly the case that hangs
its `foreach` on the open.mp/YSI5 stack, spinning forever instead of just dropping
the value and moving on.)

```pawn
foreach (new v : s)
    if (shouldDrop(v)) setremove(s, v);   // safe
```

## Multi-dimensional / nested sets

YSI's `Iterator:Name[OUTER]<INNER>` is just a plain 2D array. No special syntax:

```pawn
new veh[MAX_VEHICLES][MAX_PLAYERS];         // one independent set per vehicle
setadd(veh[vid], playerid);
foreach (new p : veh[vid]) { }              // runtime-indexed row
```

## Model note (value-set vs index-set)

YSI is an index-set: a value must be `< cap`, and value == slot. pawn-x is a
value-set: sorted distinct values of any magnitude the array holds. For ids in
`[0, cap)`, the common case, they behave identically. pawn-x can hold sparse large
values YSI can't; YSI's dense walk is ~1.28× faster. See [[Architecture]].

See [[Generators]] for lazy `iterfunc` sequences, and [[Migration from YSI]] for
the full `Iter_*` to `set*` table.
