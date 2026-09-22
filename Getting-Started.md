# Getting Started

## Build

The `tools/build.sh` script builds everything (compiler + both plugins) into `dist/`:

```sh
tools/build.sh
```

Or step by step:

```sh
# compiler (pawncc / pawnruns)
cmake -S compiler/source/compiler -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_FLAGS="-m32"
cmake --build build -j$(nproc)

# iterset plugin (set* natives)
gcc -m32 -shared -fPIC -DLINUX -Icompiler/source/amx -Icompiler/source/linux \
  deps/iterset/iterset.c -o iterset.so

# dynhook plugin (runtime hooks) — needs subhook (upstream Zeex/subhook is gone;
# clone the Dasharo/subhook or tianocore/edk2-subhook mirror into deps/subhook)
gcc -m32 -fPIC -DSUBHOOK_STATIC -c deps/subhook/subhook.c -o subhook.o
g++ -m32 -shared -fPIC -DLINUX -DSUBHOOK_STATIC -Icompiler/source/amx \
  -Icompiler/source/linux -Ideps/subhook \
  experiments/006-companion-plugin/dynhook.cpp subhook.o -o dynhook.so
```

## Compile a script

```sh
build/pawncc gm.pwn -icompiler/include -i<your-stdlib-include-dir>
```

## Deploy the plugins

Copy `iterset.so` / `dynhook.so` to the server's `plugins/` folder and list them:

- **open.mp** — `config.json` → `"pawn": { "legacy_plugins": ["iterset", "dynhook"] }`
- **SA-MP** — `server.cfg` → `plugins iterset.so dynhook.so`

Only [[Runtime Hooks]] (`dynhook`) need a plugin; the compiler `hook` keyword and
everything else run with no plugin at all.

## Hello, pawn-x

```pawn
#include <pawn-x>          // foreach + set* + iterfunc + hook + dynhook

new players[MAX_PLAYERS];

Log(const fmt[], ...) { printf(fmt, ___); }        // varargs forwarding

hook OnPlayerConnect(playerid)                      // stack multiple hooks
{
    setadd(players, playerid);
    return HOOK_CONTINUE;
}

main()
{
    foreach (new id : players) Log("online: %d", id);
}
```

> Do **not** include YSI's `y_va` / `y_iterate` / `y_hooks` in the same script.
> pawn-x reserves `foreach` and `hook` as keywords and the includes error out if
> YSI is detected. See [[Migration from YSI]].
