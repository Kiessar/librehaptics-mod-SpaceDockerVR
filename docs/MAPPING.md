# Space Docker VR EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 8 rules -> 8 effect tags) for **Space Docker VR** (`pc-SpaceDockerVR`, Steam appid 1728830).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `MissileLauncher.OnTriggerDown` | — | `SpaceDockerMissileLaunch` | Launch missile / limpet | WEAPON_RECOIL | `0.40` | Torso/`front` | 150 | 150 | — |
| 2 | `MissileLauncher.Detonate` | — | `SpaceDockerMissileDetonate` | Missile detonates | ENVIRONMENT | `0.70` | Torso/`both` | 400 | 300 | — |
| 3 | `ExplodableRocks.OnExplodeRocks` | — | `SpaceDockerRockExplode` | Rocks explode | ENVIRONMENT | `0.60` | Torso/`both` | 350 | 300 | — |
| 4 | `NukeCarrier.OnCrateExplode` | — | `SpaceDockerCrateExplode` | Crate explodes | ENVIRONMENT | `0.75` | Torso/`both` | 450 | 400 | — |
| 5 | `NukeDetonator.Explode` | — | `SpaceDockerNukeDetonate` | Nuke detonation | ENVIRONMENT | `0.90` | Torso/`both` | 600 | 800 | — |
| 6 | `RaceManager.OnHitGate` | — | `SpaceDockerGateHit` | Hit race gate | CRITICAL_IMPACT | `0.45` | Torso/`front` | 180 | 150 | — |
| 7 | `LocomotionTeleport.DoTeleport` | — | `SpaceDockerTeleport` | Teleport step | UI_FEEDBACK | `0.15` | Torso/`front` | 140 | 300 | — |
| 8 | `MissionTrigger.Trigger` | — | `SpaceDockerMissionTrigger` | Mission trigger | UI_FEEDBACK | `0.25` | Torso/`front` | 150 | 200 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `SpaceDockerMissileLaunch` | `MissileLauncher.OnTriggerDown` | WEAPON_RECOIL | combat, launch |
| `SpaceDockerMissileDetonate` | `MissileLauncher.Detonate` | ENVIRONMENT | explosion |
| `SpaceDockerRockExplode` | `ExplodableRocks.OnExplodeRocks` | ENVIRONMENT | explosion |
| `SpaceDockerCrateExplode` | `NukeCarrier.OnCrateExplode` | ENVIRONMENT | explosion |
| `SpaceDockerNukeDetonate` | `NukeDetonator.Explode` | ENVIRONMENT | explosion |
| `SpaceDockerGateHit` | `RaceManager.OnHitGate` | CRITICAL_IMPACT | impact |
| `SpaceDockerTeleport` | `LocomotionTeleport.DoTeleport` | UI_FEEDBACK | movement |
| `SpaceDockerMissionTrigger` | `MissionTrigger.Trigger` | UI_FEEDBACK | mission |
