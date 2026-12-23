# Space Docker VR EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **Space Docker VR** Steam appid 1728830, `SDVR.exe`, folder `Space Docker VR`, Unity Mono,
  BepInEx 5.4.x x64, `SpaceDockerEventTap.dll`.
- Plugin guid `dev.chris.eventforge.space_docker`, active game `pc-SpaceDockerVR`, variant `LhNative`.
- 8 hooks / 8 rules / 8 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `ExplodableRocks.OnExplodeRocks` | impact | 0.88 |
| `NukeCarrier.OnCrateExplode` | impact | 0.88 |
| `LocomotionTeleport.DoTeleport` | movement | 0.78 |
| `NukeDetonator.Explode` | impact | 0.74 |
| `RaceManager.OnHitGate` | damage | 0.74 |
| `MissileLauncher.Detonate` | impact | 0.69 |
| `MissileLauncher.OnTriggerDown` | impact | 0.68 |
| `MissionTrigger.Trigger` | impact | 0.68 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/SpaceDockerEventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
