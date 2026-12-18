# Moonlight Shutdown Save Fix

Bytecode patch for [Moonlight](https://modrinth.com/mod/moonlight)
(`fabric 26.1/mods/moonlight-26.1.2-4.2.0-fabric.jar` as of 2026-10-29; was 4.1.1 / 4.1.0 / 4.0.8), fixing a real `/stop`
crash that hits any world with Create's Train module loaded, station placed
or not.

## The bug

`MinecraftServer.stopServer()` fires Fabric API's
`ServerLifecycleEvents.SERVER_STOPPING` near the start of the method, well
before it later calls `saveAllChunks()` for the actual final shutdown save.
Moonlight's own `SERVER_STOPPING` handler
(`MoonlightFabric.lambda$onInitialize$2`) immediately nulls its static
`currentServer` field. By the time `saveAllChunks()` runs, that field is
already null.

`Utils.hackyGetRegistryAccess()` (Moonlight's own source literally calls it
"hacky") uses that server reference as its primary way to get
`RegistryAccess` server-side. With it null, and no early-registry-access
`ThreadLocal` populated for the shutdown-save thread either, it falls
through to its last resort:

```
throw new UnsupportedOperationException("Failed to get registry access. This is a bug");
```

Any mod saving `SavedData` through Moonlight's map-data serialization during
that final save hits this. Confirmed here via Create's Train Station Marker
system (`StationMarker$WrapperCodec.encode()`, which saves through
`MapDataInternal.saveCustomData()`) — reproduced 4 times in one session on a
world with **zero actual Train Stations placed**, confirming it's an
unconditional part of Create's own save routine whenever the Train module
is loaded at all, not tied to real station data.

`SavedDataStorage.collectDirtyTagsToSave` iterates every dirty `SavedData`
entry in one `HashMap.forEach` — an uncaught exception from any single
entry's `encode()` aborts the whole save call, so in principle this can
block *other*, unrelated saved data from writing during that same shutdown
save. `stopServer()`'s own outer try/catch logs "Exception stopping the
server" and swallows it, but something downstream never completes: the JVM
process stays alive instead of exiting, RCON stops responding, and the
process needs a force-kill every time. Confirmed reproducible 4 times in one
session.

## The fix

Per this project's established bytecode-patching convention (see
`spyglass-astronomy-crash-fix` and memory `mod-dedicated-server-bytecode-
patching`), inserting new logic isn't safe to hand-patch, but *removing* a
call/assignment is safe as long as it's stack-neutral. The whole bug traces
to one instruction pair in the `SERVER_STOPPING` lambda:

```
aconst_null                                ; push 1
putstatic  MoonlightFabric.currentServer   ; pop 1
```

`aconst_null` pushes exactly what `putstatic` pops, so NOPing out both
(4 bytes -> four `0x00`s) leaves a stack-neutral, still-valid method body.
The rest of the handler (`FakeLevelManager.invalidateAll()`,
`SidedInstance.clearAll()`) is untouched and still runs. The only
behavioral change: `currentServer` keeps its last real value through the
brief shutdown window instead of being nulled at the very start of it -
exactly what lets `hackyGetRegistryAccess()` succeed via its first,
non-throwing path (`server.registryAccess()`) instead of falling through to
the throw. The process exits shortly after regardless, so nothing else
depends on `currentServer` reading null during that window.

## Usage

```
python3 patch.py <input jar> <output jar>
```

The `aconst_null putstatic` sequence occurs exactly once in the class file,
confirmed before patching. If Moonlight ever gets updated, re-derive the
byte offset with `javap -p -c -constants` against the new
`MoonlightFabric.class` before assuming this pattern still matches - check
upstream first too, since Moonlight's own source already flags
`hackyGetRegistryAccess` as fragile and may fix the underlying ordering
issue properly at some point.

## Where the patched jar lives

`fabric 26.1/mods/moonlight-26.1.2-4.2.0-fabric.jar` - replaces the
unmodified jar of the same name/version. Server-loaded mod (not
client-only), so per AGENTS.md's convention this needs deploying to both
the server's own `mods/` and the local test instance's merged `mods/`
folder, and needs a full restart to take effect.

## Status

**Confirmed fixed.** Patched, deployed, restarted onto the patched jar, then
tested a real `/stop`: exited cleanly in 2 seconds, no hang, no force-kill
needed - a stark contrast to the same command hanging 4 times in a row
earlier the same session before this patch. Log confirms a genuinely clean
shutdown (`ThreadedAnvilChunkStorage: All dimensions are saved`, no
`UnsupportedOperationException`, no "Exception stopping the server").
Deployed to both the server's `mods/` and the local test instance's merged
`mods/` folder.

## Second patch: Moonlight 4.1.0's id sanity check (2026-09-26)

Moonlight 4.1.0 (needed by Haunted Harvest 4.0.3) adds a mixin on
`Identifier.<init>` that throws "Invalid ResourceLocation namespace ... Some mod
disabled vanilla id validation ... This is VERY BAD!" and trips it on purpose at
startup (`Moonlight.commonInit` parses `#invalid:ResourceLocation`). AAA Particles
2.2.3 (required by Archaion, no newer 26.1.2 build) `@Overwrite`s
`Identifier.isValidNamespace` to always return `true`, so the server crashed during
Moonlight's init. There's no config switch.

`patch.py` now also NOPs the handler's `aload_1; aload_2; invokestatic
validateNamespace` (5 bytes, stack-neutral, leaves `return`). That's exactly 4.0.8's
behaviour, which had no check. The shutdown fix is still needed in 4.1.0 (same
`aconst_null; putstatic currentServer`, same constant-pool index). Both patches are
checked for exactly one match; the second is skipped on Moonlight versions without
the class. Verified by a full local boot with Haunted Harvest, Spyglass Astronomy Sync,
and every other Moonlight dependent (Dummmmmmy, Fast Paintings).

Retest both patches whenever Moonlight or AAA Particles updates; drop the second one
if AAA Particles stops relaxing id validation.

## Third patch re-derivation: Moonlight 4.2.0 (2026-10-29)

Haunted Harvest 4.1.0 hard-requires Moonlight >= 26.1.2-4.1.3, so Moonlight 4.2.0
was adopted. Both patterns still match 4.2.0 unchanged (`aconst_null; putstatic
currentServer` at constant-pool #193, and `aload_1; aload_2; invokestatic #7;
return` in `ResourceLocationMixin`), verified with `javap -p -c -constants` before
patching. Patched jar installed as `moonlight-26.1.2-4.2.0-fabric.jar`; the patched
4.1.1 jar is kept in `.backups/replaced-mods/2026-10-29/`.

## Moonlight 4.4.5 (2026-12-17): shutdown fix upstream

4.4.5 moved `currentServer = null` into its `SERVER_STOPPED` handler (bootstrap method #3 ->
`lambda$onInitialize$3`), after the final save, so the shutdown patch is no longer needed. `patch.py` lists 4.4.5's
pattern (`aconst_null; putstatic #216`) with no replacement and leaves that class alone; the id-validation patch still
applies (AAA Particles unchanged). Verified: local `/stop` logged `All dimensions are saved` and the process exited.
