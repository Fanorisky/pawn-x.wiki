# Entity Iterators

Ready-made iterators for the common game entities, built on the native
[[Iteration]] (`foreach` + `set*`) and [[Hooks]]. Each one needs the `iterset`
companion plugin for the `set*` natives.

## Players (`<players>`), auto-tracked

A player's lifecycle is callback-driven, so `Player` just maintains itself by
hooking connect/disconnect. No wrappers, nothing to call:

```pawn
#include <players>

foreach (new id : Player) { /* every connected player, ascending id */ }
```

It hooks `OnPlayerConnect`/`OnPlayerDisconnect` and seeds already-connected players
on `OnGameModeInit` (define `PLAYERS_NO_SEED` to skip the seed).

## Vehicles / Actors (`<vehicles>`, `<actors>`), tracked wrappers

Vehicles and actors are different: they're created by natives
(`CreateVehicle`/`CreateActor`), and pawn-x doesn't hook native call sites (see
[[Architecture]]). So instead of auto-tracking, these ship thin wrappers that keep
a set in sync as they call the native:

```pawn
#include <vehicles>

new v = Vehicle_Create(model, x, y, z, angle, colour1, colour2, respawnDelay);
foreach (new id : Vehicle) { /* every tracked vehicle */ }
Vehicle_Destroy(v);
```

`<actors>` is identical: `Actor_Create(skin, x, y, z, angle)` / `Actor_Destroy(id)`
plus the `Actor` set.

### Limitation

Only entities created through the wrapper land in the set. A raw `CreateVehicle`
call, or a vehicle made by another script, isn't tracked. True auto-tracking of
every vehicle would need native-call interception in the companion plugin, which
is deferred; the wrapper is the portable, no-surprises choice for now.

## vs YSI

YSI ships `Iterator:Player/Vehicle/Actor` auto-maintained (it wraps the natives via
ALS macros). pawn-x matches Player transparently, and Vehicle/Actor via explicit
wrappers, all on the native `foreach`/`set*`/`hook`. No macros, no bytecode scan.
See [[Migration from YSI]].
