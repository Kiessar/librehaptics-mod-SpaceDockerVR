# Space Docker VR EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **Space Docker VR** (Steam appid 1728830, Unity Mono).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 8 hooks, 8 LHFX rules,
8 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-SpaceDockerVR")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `SpaceDockerEventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `SpaceDockerEventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 5.4.x x64 (Mono) installed in the game folder (the zip carries only the plugin DLL).

**Extra runtime file:** this game's `Managed` folder lacks a usable Newtonsoft.Json, so the release zip ships `Newtonsoft.Json.dll` (v13, public NuGet build) next to the plugin; drop both into `BepInEx/plugins/`.

Config: `BepInEx/config/dev.chris.eventforge.spacedocker.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/SpaceDockerEventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `SpaceDockerMissileLaunch` | `MissileLauncher.OnTriggerDown` | WEAPON_RECOIL | `0.40` | `front` | 150 |
| `SpaceDockerMissileDetonate` | `MissileLauncher.Detonate` | ENVIRONMENT | `0.70` | `both` | 400 |
| `SpaceDockerRockExplode` | `ExplodableRocks.OnExplodeRocks` | ENVIRONMENT | `0.60` | `both` | 350 |
| `SpaceDockerCrateExplode` | `NukeCarrier.OnCrateExplode` | ENVIRONMENT | `0.75` | `both` | 450 |
| `SpaceDockerNukeDetonate` | `NukeDetonator.Explode` | ENVIRONMENT | `0.90` | `both` | 600 |
| `SpaceDockerGateHit` | `RaceManager.OnHitGate` | CRITICAL_IMPACT | `0.45` | `front` | 180 |
| `SpaceDockerTeleport` | `LocomotionTeleport.DoTeleport` | UI_FEEDBACK | `0.15` | `front` | 140 |
| `SpaceDockerMissionTrigger` | `MissionTrigger.Trigger` | UI_FEEDBACK | `0.25` | `front` | 150 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/SpaceDockerEventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
