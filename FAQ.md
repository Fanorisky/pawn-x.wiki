# FAQ

**Is pawn-x a drop-in for YSI?**
For the language core (varargs, iterators, hooks) it's close to drop-in; the tables
in [[Migration from YSI]] show the mapping. It's a *replacement*, not a co-resident,
so you remove the YSI includes. Other YSI libraries (`y_commands`, `y_ini`,
`y_inline`, `y_timers`, …) are out of scope and unaffected.

**Can I use it alongside YSI?**
No. pawn-x reserves `foreach` and `hook` as compiler keywords, which clash with
YSI's macros. The pawn-x includes detect a YSI include and stop with a clear error.
Pick one.

**Do I need the plugins?**
Only [[Runtime Hooks]] (`dynhook`) need a plugin, and `set*` iteration needs the
`iterset` plugin on the server. The `hook`, `foreach`, `iterfunc`, and `___`
compiler features run with no plugin. See [[Getting Started]].

**Does it work on SA-MP, or only open.mp?**
Both, from one build. See [[Portability]].

**Is it faster than YSI?**
The iteration walk is ~1.28× slower than YSI's dense index-set, but `setadd` and
memory are better, and the AMX is ~19× smaller. Compiler `hook` has zero
per-dispatch cost (like YSI); `dynhook` costs a lookup per handler and is meant for
the runtime-mutable case. See [[Architecture]].

**Why not just fix YSI?**
YSI patches limitations from the script side (macros, `#emit`, runtime bytecode
rewriting). pawn-x's thesis is that the compiler is the right place for these,
which kills the fragility (JIT-sensitivity, `y_amx`/`fixes` dependencies) at the
source. See [[Architecture]].

**`foreach` used to be `set_foreach`. Did it change?**
Yes. It was `set_foreach` back when pawn-x aimed to coexist with YSI. Once it
became a standalone replacement, the keyword was reclaimed to plain `foreach`.

**Where's the proof it works?**
Every feature has an experiment folder in the repo (`experiments/00N-*/RESULT.md`)
with output captured from a real `omp-server`, diffed against YSI.

**subhook won't clone, the repo is gone?**
Upstream `Zeex/subhook` was removed. Use a mirror (`Dasharo/subhook` or
`tianocore/edk2-subhook`); `tools/build.sh` clones one automatically.
