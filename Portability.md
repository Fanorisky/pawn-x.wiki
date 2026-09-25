# Portability

The whole pawn-x stack runs on both SA-MP (`samp03svr`) and open.mp from one
build. That was a deliberate design constraint, and it's why the runtime pillar
uses a subhook on `amx_Exec` rather than an open.mp-only SDK component.

| layer | samp03svr | open.mp |
|---|---|---|
| compiler features (`___`, `foreach`, `iterfunc`, `hook`) | ✅ plain AMX, no new opcodes, `sNAMEMAX`=31 | ✅ |
| `iterset` / `dynhook` natives (legacy plugin ABI) | ✅ | ✅ |
| `dynhook` interception (`subhook` on `amx_Exec`) | ✅ classic technique | ✅ |
| (rejected) an open.mp SDK **component** | ❌ no component system | ✅ only |

## Why the compiler output is portable

- No new opcodes: every feature lowers to standard AMX instructions (verified by
  disassembly), so any AMX interpreter runs it.
- `sNAMEMAX` = 31, same as SA-MP, so public/callback names resolve on both.
- Hidden hook functions are resolved by address at assembly time, not by name, so
  their internal names never hit the host's name-length limit.

## Why the plugins are portable

Both plugins use the classic SA-MP legacy-plugin ABI: `Supports` / `Load(ppData)`
reading the AMX exports table at `ppData[16]` / `AmxLoad` / `amx_Register`, which
open.mp re-implements for compatibility. The AMX export indices are the canonical
SA-MP order. `dynhook`'s `amx_Exec` inline hook is the same approach crashdetect,
YSF, and sampgdk have used on SA-MP for years.

Build the `.so` for the target's architecture. Both stock servers are 32-bit, so
that's what you compile for, and the same binary drops into either one's `plugins/`
folder without a rebuild. See [[Getting Started]].
