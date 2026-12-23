# EventForge extraction report - space-docker

source: dump/space-docker\dump.cs
generated: 2026-12-19T09:43:37 by eventforge 0.1.0

types: 833   methods: 4361   candidates: 366   kept: 366

## Categories

| category | events | best |
|---|---|---|
| impact | 95 | BlackHole.OnTriggerEnter (0.94) |
| progression | 77 | FallbackController.UnlockAchievement (0.80) |
| ui | 72 | BindingPanelToggler.OnCloseMenu (0.78) |
| movement | 35 | LocomotionTeleport.DoTeleport (0.78) |
| signal | 32 | BindingPanelToggler.onChangeStateAny (0.45) |
| death | 23 | Rewired.UI.ControlMapper.CalibrationWindow.OnDeadzoneValueChange (0.80) |
| combat | 17 | DebugLevelReloader.ReloadLevel (0.70) |
| damage | 7 | RaceManager.OnHitGate (0.74) |
| item | 6 | PlayFabCustomEvents.OnEquipUnlockable (0.73) |
| status | 2 | SpinStopperLimpet.DoSlowDown (0.62) |

## Player candidates

- none found (declare the player type by hand in events.json -> "player")

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.94 | `BlackHole.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `BlackHole.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `BlackholeSingularity.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `BrakeGate.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `CargoHold.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Editor_DebugCollisionEnter.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `ExplodableRocks.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `ExplodableRocks.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `GravityZone.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `JumpGate.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Missile.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `NukeSafeZone.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `NukeSafeZone.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `OculusSampleFramework.GrabManager.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider otherCollider)` |
| 0.94 | `OculusSampleFramework.GrabManager.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider otherCollider)` |
| 0.94 | `Pixelplacement.ColliderButton.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Pixelplacement.ColliderButton.OnTriggerExit` | impact | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Pixelplacement.ColliderButton.OnTriggerStay` | impact | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `RaceGate.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `RecksiCan.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Ship.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.94 | `SpinStopperLimpet.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.94 | `StuckCrateCollider.OnCollisionEnter` | impact | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Turret.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `UnlockablePickup.OnTriggerEnter` | impact | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.88 | `CanLeak.OnCanCollision` | impact | `public void OnCanCollision(float impulse, UnityEngine.Vector3 point)` |
| 0.88 | `ExplodableRocks.OnExplodeRocks` | impact | `public void OnExplodeRocks()` |
| 0.88 | `NukeCarrier.OnCrateExplode` | impact | `public void OnCrateExplode()` |
| 0.88 | `PS5HMDRumble.OnCollision` | impact | `public void OnCollision(UnityEngine.Collision collision, PS5HMDRumble.CollisionSource source)` |
| 0.88 | `ShipAudioManager.OnCollision` | impact | `public void OnCollision(UnityEngine.Collision col)` |
| 0.82 | `ExplodableRocks.OnNukeExplode` | impact | `private void OnNukeExplode(Crate explodedCrate, UnityEngine.Vector3 explodePos)` |
| 0.82 | `VignetteMenu.OnToggleCrash` | impact | `private void OnToggleCrash()` |
| 0.80 | `OculusSampleFramework.InteractableTool.ClearAllCurrentCollisionInfos` | impact | `public void ClearAllCurrentCollisionInfos()` |
| 0.80 | `OculusSampleFramework.InteractableTool.UpdateLatestCollisionData` | impact | `public virtual void UpdateLatestCollisionData()` |
| 0.80 | `VisualHand.UpdateCollision` | impact | `public void UpdateCollision()` |
| 0.80 | `FallbackController.UnlockAchievement` | progression | `public override void UnlockAchievement(string achievementID)` |
| 0.80 | `OculusController.UnlockAchievement` | progression | `public override void UnlockAchievement(string achievementID)` |
| 0.80 | `Rewired.UI.ControlMapper.CalibrationWindow.OnDeadzoneValueChange` | death | `public void OnDeadzoneValueChange(float value)` |
| 0.80 | `SteamworksController.UnlockAchievement` | progression | `public override void UnlockAchievement(string achievementID)` |
| 0.78 | `BindingPanelToggler.OnCloseMenu` | ui | `public void OnCloseMenu()` |
| 0.78 | `BindingPanelToggler.OnPressDeployLevelSelectPanel` | ui | `public void OnPressDeployLevelSelectPanel()` |
| 0.78 | `BindingPanelToggler.OnPressMenu` | ui | `public void OnPressMenu(BindingPanelToggler.PanelMenu menu)` |
| 0.78 | `DropdownSample.OnButtonClick` | ui | `public void OnButtonClick()` |
| 0.78 | `LocomotionTeleport.DoTeleport` | movement | `public void DoTeleport()` |
| 0.78 | `LocomotionTeleport.OnUpdateTeleportDestination` | movement | `public void OnUpdateTeleportDestination(bool isValidDestination, System.Nullable<UnityEngine.Vector3> position, System.Nullable<UnityEngine.Quaternion> rotation, System.Nullable<UnityEngine.Quaternion> landingRotation)` |
| 0.78 | `Rewired.Demos.PlayerPointerEventHandlerExample.OnPointerClick` | ui | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `TMPro.Examples.TMP_TextSelector_B.OnPointerClick` | ui | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `Teleportable.OnTeleport` | movement | `public void OnTeleport()` |
| 0.75 | `Missile.Detonate` | impact | `public void Detonate(bool viaCollision, bool withPFX)` |
| 0.75 | `OculusSampleFramework.ButtonController.UpdateCollisionDepth` | impact | `public override void UpdateCollisionDepth(OculusSampleFramework.InteractableTool interactableTool, OculusSampleFramework.InteractableCollisionDepth oldCollisionDepth, OculusSampleFramework.InteractableCollisionDepth newCollisionDepth)` |
| 0.75 | `NukeDetonator.onExplode` | impact | `public static UnityEngine.Events.UnityEvent<Crate, UnityEngine.Vector3> onExplode` |
| 0.74 | `NukeDetonator.Explode` | impact | `private void Explode()` |
| 0.74 | `OVRTouchSample.Hand.CollisionEnable` | impact | `private void CollisionEnable(bool enabled)` |
| 0.74 | `OculusController.UnlockAchievementCallback` | progression | `private void UnlockAchievementCallback(Oculus.Platform.Message<Oculus.Platform.Models.AchievementUpdate> msg)` |
| 0.74 | `RaceManager.OnHitGate` | damage | `public void OnHitGate(RaceGate gate)` |
| 0.73 | `LeaderboardPanel.OnPress_MyScore` | progression | `public void OnPress_MyScore()` |
| 0.73 | `PlayFabCustomEvents.OnEquipUnlockable` | item | `public void OnEquipUnlockable(Unlockable unlockable)` |
| 0.73 | `RecksiCan.OnHooverCrushComplete` | progression | `public void OnHooverCrushComplete()` |

## combat (17)

| score | id | signature |
|---|---|---|
| 0.70 | `DebugLevelReloader.ReloadLevel` | `public void ReloadLevel()` |
| 0.68 | `LocomotionTeleport.OnUpdateAimData` | `public void OnUpdateAimData(LocomotionTeleport.AimData aimData)` |
| 0.66 | `CCDebug.DrawSphereCast(Vector3,Vector3,Color,Color,bool,float,bool)` | `public static void DrawSphereCast(UnityEngine.Vector3 StartPos, UnityEngine.Vector3 EndPos, UnityEngine.Color StartColour, UnityEngine.Color EndColour, bool bIsPersistent, float Radius, bool bIsWireSphere)` |
| 0.66 | `CCDebug.DrawSphereCast(Vector3,Vector3,Color,Color,float,float,bool)` | `public static void DrawSphereCast(UnityEngine.Vector3 StartPos, UnityEngine.Vector3 EndPos, UnityEngine.Color StartColour, UnityEngine.Color EndColour, float Duration, float Radius, bool bIsWireSphere)` |
| 0.64 | `ExtraButtonManager.ShootLimpetSequential` | `private void ShootLimpetSequential()` |
| 0.64 | `ExtraButtonManager.ShootMissileSequential` | `private void ShootMissileSequential()` |
| 0.60 | `CCDebug.DrawSphereCast(Vector3,Vector3,Color,Color,float,float,bool,ELifeTimeMode)` | `private static void DrawSphereCast(UnityEngine.Vector3 StartPos, UnityEngine.Vector3 EndPos, UnityEngine.Color StartColour, UnityEngine.Color EndColour, float Duration, float Radius, bool bIsWireSphere, CCDebug.ELifeTimeMode Mode)` |
| 0.57 | `Turret.DoRandomAim` | `private System.Collections.IEnumerator DoRandomAim()` |
| 0.51 | `OculusSampleFramework.ButtonController.FireInteractionEventsOnDepth` | `private void FireInteractionEventsOnDepth(OculusSampleFramework.InteractableCollisionDepth oldDepth, OculusSampleFramework.InteractableTool collidingTool, OculusSampleFramework.InteractionType interactionType)` |
| 0.49 | `LocomotionTeleport.AimStateCoroutine` | `protected System.Collections.IEnumerator AimStateCoroutine()` |
| 0.49 | `LocomotionTeleport.CancelAimStateCoroutine` | `protected System.Collections.IEnumerator CancelAimStateCoroutine()` |
| 0.49 | `TeleportAimVisualLaser.EnterAimState` | `private void EnterAimState()` |
| 0.49 | `TeleportAimVisualLaser.ExitAimState` | `private void ExitAimState()` |
| 0.49 | `TeleportAimVisualLaser.UpdateAimData` | `private void UpdateAimData(LocomotionTeleport.AimData obj)` |
| 0.49 | `TeleportOrientationHandler.UpdateAimData` | `private void UpdateAimData(LocomotionTeleport.AimData aimData)` |
| 0.49 | `TeleportTargetHandler.ResetAimData` | `protected virtual void ResetAimData()` |
| 0.44 | `TeleportTargetHandler.TargetAimCoroutine` | `private System.Collections.IEnumerator TargetAimCoroutine()` |

## damage (7)

| score | id | signature |
|---|---|---|
| 0.74 | `RaceManager.OnHitGate` | `public void OnHitGate(RaceGate gate)` |
| 0.66 | `Rewired.UI.ControlMapper.Window.TakeInputFocus` | `public virtual void TakeInputFocus()` |
| 0.61 | `Filming_ProcGen_Orbital_Shot.TakeScreenshot` | `public System.Collections.IEnumerator TakeScreenshot(string fileName)` |
| 0.61 | `Rewired.UI.ControlMapper.CalibrationWindow.TakeInputFocus` | `public override void TakeInputFocus()` |
| 0.61 | `Rewired.UI.ControlMapper.InputBehaviorWindow.TakeInputFocus` | `public override void TakeInputFocus()` |
| 0.50 | `OculusSampleFramework.RayTool.FindPrimaryRaycastHit` | `private OculusSampleFramework.Interactable FindPrimaryRaycastHit(UnityEngine.Vector3 rayOrigin, UnityEngine.Vector3 rayDirection)` |
| 0.45 | `OculusSampleFramework.DistanceGrabber.HitInfoToGrabbable` | `private static OculusSampleFramework.DistanceGrabbable HitInfoToGrabbable(UnityEngine.RaycastHit hitInfo)` |

## death (23)

| score | id | signature |
|---|---|---|
| 0.80 | `Rewired.UI.ControlMapper.CalibrationWindow.OnDeadzoneValueChange` | `public void OnDeadzoneValueChange(float value)` |
| 0.69 | `OculusSampleFramework.BoneCapsuleTriggerLogic.CleanUpDeadColliders` | `private void CleanUpDeadColliders()` |
| 0.68 | `Rewired.UI.ControlMapper.CalibrationWindow.OnDeadzoneCancel` | `public void OnDeadzoneCancel()` |
| 0.67 | `DeadzoneSlider.OnPressDeadzoneDown` | `private void OnPressDeadzoneDown()` |
| 0.67 | `DeadzoneSlider.OnPressDeadzoneUp` | `private void OnPressDeadzoneUp()` |
| 0.67 | `Joystick.PlayDeadzoneDownNote` | `private void PlayDeadzoneDownNote()` |
| 0.67 | `Joystick.PlayDeadzoneUpNote` | `private void PlayDeadzoneUpNote()` |
| 0.65 | `HOTAS.InputWithScaledRadialDeadZone` | `public static UnityEngine.Vector2 InputWithScaledRadialDeadZone(float horizontalInput, float verticalInput)` |
| 0.65 | `Joystick.InputWithScaledRadialDeadZone` | `public static UnityEngine.Vector2 InputWithScaledRadialDeadZone(float horizontalInput, float verticalInput, bool isThumbstick)` |
| 0.63 | `HOTAS.ApplyDeadzone` | `public static float ApplyDeadzone(float inputValue, float deadzone)` |
| 0.62 | `ProceduralGenerationDebugger.DestroyGeneration_Button` | `public void DestroyGeneration_Button()` |
| 0.62 | `RemoveInactiveGameObjects.DestroyAllInactiveGameObjects` | `public void DestroyAllInactiveGameObjects()` |
| 0.59 | `Joystick.TryDoDeadzoneFeedback` | `private void TryDoDeadzoneFeedback(bool isEnteringDeadzone)` |
| 0.59 | `Joystick.UpdateDeadzoneFeedback` | `private void UpdateDeadzoneFeedback()` |
| 0.57 | `ProceduralGenerationDebugger.DestroyGeneration` | `public System.Collections.IEnumerator DestroyGeneration()` |
| 0.57 | `Rewired.Utils.ExternalTools.Destroy` | `public void Destroy()` |
| 0.57 | `SpinStopperLimpet.onLimpetDestroy` | (UnityEvent field) |
| 0.57 | `WSP_Ref.DestroyWSP` | `public void DestroyWSP()` |
| 0.56 | `HandManager.DestroyHandPreviews` | `private void DestroyHandPreviews()` |
| 0.54 | `Rewired.UI.ControlMapper.CalibrationWindow.RedrawDeadzone` | `private void RedrawDeadzone()` |
| 0.52 | `SeedEntity.StartDestroy` | `public System.Collections.IEnumerator StartDestroy()` |
| 0.46 | `WorldState.Destroy` | `protected override System.Collections.IEnumerator Destroy()` |
| 0.46 | `WorldStateData.Destroy` | `protected override System.Collections.IEnumerator Destroy()` |

## impact (95)

| score | id | signature |
|---|---|---|
| 0.94 | `BlackHole.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `BlackHole.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `BlackholeSingularity.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `BrakeGate.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `CargoHold.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Editor_DebugCollisionEnter.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `ExplodableRocks.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `ExplodableRocks.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `GravityZone.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `JumpGate.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Missile.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `NukeSafeZone.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `NukeSafeZone.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `OculusSampleFramework.GrabManager.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider otherCollider)` |
| 0.94 | `OculusSampleFramework.GrabManager.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider otherCollider)` |
| 0.94 | `Pixelplacement.ColliderButton.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `Pixelplacement.ColliderButton.OnTriggerExit` | `private void OnTriggerExit(UnityEngine.Collider other)` |
| 0.94 | `Pixelplacement.ColliderButton.OnTriggerStay` | `private void OnTriggerStay(UnityEngine.Collider other)` |
| 0.94 | `RaceGate.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `RecksiCan.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Ship.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.94 | `SpinStopperLimpet.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision col)` |
| 0.94 | `StuckCrateCollider.OnCollisionEnter` | `private void OnCollisionEnter(UnityEngine.Collision collision)` |
| 0.94 | `Turret.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.94 | `UnlockablePickup.OnTriggerEnter` | `private void OnTriggerEnter(UnityEngine.Collider other)` |
| 0.88 | `CanLeak.OnCanCollision` | `public void OnCanCollision(float impulse, UnityEngine.Vector3 point)` |
| 0.88 | `ExplodableRocks.OnExplodeRocks` | `public void OnExplodeRocks()` |
| 0.88 | `NukeCarrier.OnCrateExplode` | `public void OnCrateExplode()` |
| 0.88 | `PS5HMDRumble.OnCollision` | `public void OnCollision(UnityEngine.Collision collision, PS5HMDRumble.CollisionSource source)` |
| 0.88 | `ShipAudioManager.OnCollision` | `public void OnCollision(UnityEngine.Collision col)` |
| 0.82 | `ExplodableRocks.OnNukeExplode` | `private void OnNukeExplode(Crate explodedCrate, UnityEngine.Vector3 explodePos)` |
| 0.82 | `VignetteMenu.OnToggleCrash` | `private void OnToggleCrash()` |
| 0.80 | `OculusSampleFramework.InteractableTool.ClearAllCurrentCollisionInfos` | `public void ClearAllCurrentCollisionInfos()` |
| 0.80 | `OculusSampleFramework.InteractableTool.UpdateLatestCollisionData` | `public virtual void UpdateLatestCollisionData()` |
| 0.80 | `VisualHand.UpdateCollision` | `public void UpdateCollision()` |
| 0.75 | `Missile.Detonate` | `public void Detonate(bool viaCollision, bool withPFX)` |
| 0.75 | `OculusSampleFramework.ButtonController.UpdateCollisionDepth` | `public override void UpdateCollisionDepth(OculusSampleFramework.InteractableTool interactableTool, OculusSampleFramework.InteractableCollisionDepth oldCollisionDepth, OculusSampleFramework.InteractableCollisionDepth newCollisionDepth)` |
| 0.75 | `NukeDetonator.onExplode` | (UnityEvent field) |
| 0.74 | `NukeDetonator.Explode` | `private void Explode()` |
| 0.74 | `OVRTouchSample.Hand.CollisionEnable` | `private void CollisionEnable(bool enabled)` |
| 0.69 | `MissileLauncher.Detonate` | `private void Detonate()` |
| 0.68 | `MissileLauncher.OnTriggerDown` | `public void OnTriggerDown()` |
| 0.68 | `MissionTrigger.Trigger` | `public void Trigger()` |
| 0.64 | `HiLoIndicator.OnEnterHiMode` | `public void OnEnterHiMode()` |
| 0.64 | `HiLoIndicator.OnEnterLoMode` | `public void OnEnterLoMode()` |
| 0.64 | `NukeDetonator.OnEnterHold` | `public void OnEnterHold()` |
| 0.64 | `NukeDetonator.OnExitHold` | `public void OnExitHold()` |
| 0.64 | `Rewired.Demos.PlayerPointerEventHandlerExample.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `Rewired.Demos.PlayerPointerEventHandlerExample.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `ShipInput.OnEnterBindingState` | `public void OnEnterBindingState()` |
| 0.64 | `ShipInput.OnExitBindingState` | `public void OnExitBindingState()` |
| 0.64 | `TMPro.Examples.TMP_TextSelector_A.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `TMPro.Examples.TMP_TextSelector_A.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `TMPro.Examples.TMP_TextSelector_B.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `TMPro.Examples.TMP_TextSelector_B.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `TMPro.TMP_TextEventHandler.OnPointerEnter` | `public void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.64 | `TMPro.TMP_TextEventHandler.OnPointerExit` | `public void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.63 | `MissionParameter.Trigger` | `public void Trigger()` |
| ... | 35 more | |

## item (6)

| score | id | signature |
|---|---|---|
| 0.73 | `PlayFabCustomEvents.OnEquipUnlockable` | `public void OnEquipUnlockable(Unlockable unlockable)` |
| 0.72 | `UnlockablesMenu.OnToggleEquipButton` | `private void OnToggleEquipButton(int index, bool equip)` |
| 0.70 | `UnlockableEquipper.EquipUnlockable` | `public void EquipUnlockable(Unlockable unlockable)` |
| 0.67 | `SeatMover.OnDropJoystick` | `private void OnDropJoystick(Joystick stick, XRHandInteractor oldHand)` |
| 0.59 | `TargetMFDUI.UpdateDropOffVisual` | `private void UpdateDropOffVisual()` |
| 0.54 | `RaceSpline.MoveItemOnSpline` | `private void MoveItemOnSpline(RaceSpline.Item item)` |

## movement (35)

| score | id | signature |
|---|---|---|
| 0.78 | `LocomotionTeleport.DoTeleport` | `public void DoTeleport()` |
| 0.78 | `LocomotionTeleport.OnUpdateTeleportDestination` | `public void OnUpdateTeleportDestination(bool isValidDestination, System.Nullable<UnityEngine.Vector3> position, System.Nullable<UnityEngine.Quaternion> rotation, System.Nullable<UnityEngine.Quaternion> landingRotation)` |
| 0.78 | `Teleportable.OnTeleport` | `public void OnTeleport()` |
| 0.70 | `LocomotionTeleport.RecycleTeleportDestination` | `public void RecycleTeleportDestination(TeleportDestination oldDestination)` |
| 0.70 | `TeleportDestination.UpdateTeleportDestination` | `public virtual void UpdateTeleportDestination(bool isValidDestination, System.Nullable<UnityEngine.Vector3> position, System.Nullable<UnityEngine.Quaternion> rotation, System.Nullable<UnityEngine.Quaternion> landingRotation)` |
| 0.65 | `DoubleFilteredConstInterp.TeleportValues` | `public void TeleportValues(float teleportTo)` |
| 0.64 | `LocomotionSampleSupport.SetupLeftStrafeRightTeleport` | `private void SetupLeftStrafeRightTeleport()` |
| 0.64 | `LocomotionSampleSupport.SetupNodeTeleport` | `private void SetupNodeTeleport()` |
| 0.64 | `LocomotionSampleSupport.SetupTeleportDefaults` | `private void SetupTeleportDefaults()` |
| 0.64 | `LocomotionSampleSupport.SetupTwoStickTeleport` | `private void SetupTwoStickTeleport()` |
| 0.64 | `LocomotionTeleport.CreateNewTeleportDestination` | `protected void CreateNewTeleportDestination()` |
| 0.64 | `Rewired.UI.ControlMapper.ControlMapper.OnCalibrateAxisStep1WindowUpdate` | `private void OnCalibrateAxisStep1WindowUpdate(int windowId)` |
| 0.64 | `Rewired.UI.ControlMapper.ControlMapper.OnCalibrateAxisStep2WindowUpdate` | `private void OnCalibrateAxisStep2WindowUpdate(int windowId)` |
| 0.59 | `ExtraButtonManager.UpdateMode_Boost` | `private void UpdateMode_Boost()` |
| 0.59 | `LocomotionTeleport.CancelTeleportStateCoroutine` | `protected System.Collections.IEnumerator CancelTeleportStateCoroutine()` |
| 0.59 | `LocomotionTeleport.PostTeleportStateCoroutine` | `protected System.Collections.IEnumerator PostTeleportStateCoroutine()` |
| 0.59 | `LocomotionTeleport.PreTeleportStateCoroutine` | `protected System.Collections.IEnumerator PreTeleportStateCoroutine()` |
| 0.59 | `RaceSpline.SpawnBoostGate` | `private void SpawnBoostGate()` |
| 0.59 | `RaceSpline.SpawnBrakeGate` | `private void SpawnBrakeGate()` |
| 0.59 | `TeleportOrientationHandler360.InitializeTeleportDestination` | `protected override void InitializeTeleportDestination()` |
| 0.59 | `TeleportOrientationHandler360.UpdateTeleportDestination` | `protected override void UpdateTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerHMD.InitializeTeleportDestination` | `protected override void InitializeTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerHMD.UpdateTeleportDestination` | `protected override void UpdateTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerThumbstick.InitializeTeleportDestination` | `protected override void InitializeTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerThumbstick.UpdateTeleportDestination` | `protected override void UpdateTeleportDestination()` |
| 0.59 | `TeleportTransitionBlink.LocomotionTeleportOnEnterStateTeleporting` | `protected override void LocomotionTeleportOnEnterStateTeleporting()` |
| 0.59 | `TeleportTransitionInstant.LocomotionTeleportOnEnterStateTeleporting` | `protected override void LocomotionTeleportOnEnterStateTeleporting()` |
| 0.59 | `TeleportTransitionWarp.LocomotionTeleportOnEnterStateTeleporting` | `protected override void LocomotionTeleportOnEnterStateTeleporting()` |
| 0.56 | `Rewired.UI.ControlMapper.ControlMapper.ShowCalibrateAxisStep1Window` | `private void ShowCalibrateAxisStep1Window()` |
| 0.56 | `Rewired.UI.ControlMapper.ControlMapper.ShowCalibrateAxisStep2Window` | `private void ShowCalibrateAxisStep2Window()` |
| 0.54 | `TeleportInputHandler.TeleportAimCoroutine` | `private System.Collections.IEnumerator TeleportAimCoroutine()` |
| 0.54 | `TeleportInputHandler.TeleportReadyCoroutine` | `private System.Collections.IEnumerator TeleportReadyCoroutine()` |
| 0.54 | `TeleportTargetHandlerNavMesh.ConsiderTeleport` | `protected override bool ConsiderTeleport(UnityEngine.Vector3 start, ref UnityEngine.Vector3 end)` |
| 0.54 | `TeleportTargetHandlerNode.ConsiderTeleport` | `protected override bool ConsiderTeleport(UnityEngine.Vector3 start, ref UnityEngine.Vector3 end)` |
| 0.54 | `TeleportTargetHandlerPhysical.ConsiderTeleport` | `protected override bool ConsiderTeleport(UnityEngine.Vector3 start, ref UnityEngine.Vector3 end)` |

## progression (77)

| score | id | signature |
|---|---|---|
| 0.80 | `FallbackController.UnlockAchievement` | `public override void UnlockAchievement(string achievementID)` |
| 0.80 | `OculusController.UnlockAchievement` | `public override void UnlockAchievement(string achievementID)` |
| 0.80 | `SteamworksController.UnlockAchievement` | `public override void UnlockAchievement(string achievementID)` |
| 0.74 | `OculusController.UnlockAchievementCallback` | `private void UnlockAchievementCallback(Oculus.Platform.Message<Oculus.Platform.Models.AchievementUpdate> msg)` |
| 0.73 | `LeaderboardPanel.OnPress_MyScore` | `public void OnPress_MyScore()` |
| 0.73 | `RecksiCan.OnHooverCrushComplete` | `public void OnHooverCrushComplete()` |
| 0.72 | `OculusLeaderboard.SubmitScore` | `public override void SubmitScore(string leaderboardName, int score)` |
| 0.72 | `SteamLeaderboard.SubmitScore` | `public override void SubmitScore(string leaderboardName, int score)` |
| 0.70 | `MissileLauncher.OnLevelReset` | `public void OnLevelReset()` |
| 0.69 | `OculusLeaderboard.SubmitScoreComplete` | `private void SubmitScoreComplete(Oculus.Platform.Message<bool> message)` |
| 0.68 | `PlayFabCustomEvents.OnUnlockUnlockable` | `public void OnUnlockUnlockable(Unlockable unlockable)` |
| 0.67 | `LeaderboardManager.SubmitRawScore` | `public static void SubmitRawScore(string leaderboardName, int score)` |
| 0.67 | `SteamLeaderboard.SubmitScoreAsync` | `public System.Threading.Tasks.Task SubmitScoreAsync(string leaderboardName, int score)` |
| 0.66 | `LeaderboardConverter.ConvertScore` | `private int ConvertScore(int score)` |
| 0.65 | `AuthoredNukeCarrierPoint.Spawn` | `public void Spawn()` |
| 0.65 | `PlayFabCustomEvents.OnFinishedLevel` | `public void OnFinishedLevel(string levelName, float finishedTime)` |
| 0.65 | `PlayFabCustomEvents.OnQuitLevel` | `public void OnQuitLevel(string levelName, float finishedTime, int cratesRemaining)` |
| 0.65 | `PlayFabCustomEvents.OnStartedLevel` | `public void OnStartedLevel(string levelName)` |
| 0.64 | `LevelSelectScreen.OnPressLevelButton` | `private void OnPressLevelButton(int index)` |
| 0.64 | `ObjectiveManager.OnChangePreviewLevel` | `private void OnChangePreviewLevel()` |
| 0.64 | `RaceManager.OnLoadRaceLevel` | `private void OnLoadRaceLevel()` |
| 0.63 | `PlayFabManager.OnComplete` | `public static void OnComplete(PlayFab.ClientModels.LoginResult obj)` |
| 0.63 | `PlayFabManager.OnCompleteUpdateUserTitleDisplayName` | `public static void OnCompleteUpdateUserTitleDisplayName(PlayFab.ClientModels.UpdateUserTitleDisplayNameResult result)` |
| 0.62 | `Cockpit.LoadLevel` | `public void LoadLevel(LevelData levelData)` |
| 0.62 | `LeaderboardManager.ConvertLegacyLeaderboardScore` | `public static float ConvertLegacyLeaderboardScore(int score)` |
| 0.62 | `ObjectiveManager.QuitLevel` | `public void QuitLevel()` |
| 0.62 | `Clipboard_Controls101.DoObjective` | `private System.Collections.IEnumerator DoObjective(Controls101_Objective obj)` |
| 0.60 | `AchievementManager.Unlock` | `public static void Unlock(string achievement)` |
| 0.59 | `BlackHole.RandomizeSpawn` | `private void RandomizeSpawn(int i, RandomInstance rnd)` |
| 0.59 | `CalibrationControllerSwitcher.QuestNative` | `private void QuestNative()` |
| 0.59 | `DuplicateOnAwake.DelayedSpawnStuff` | `private void DelayedSpawnStuff()` |
| 0.59 | `GraphicsManager.QuestLateUpdate` | `private void QuestLateUpdate()` |
| 0.59 | `LeaderboardPanel.DebugScore` | `private void DebugScore(int rawScore)` |
| 0.59 | `LeaderboardPanel.Update_MyScore` | `private void Update_MyScore(PlayFab.ClientModels.GetLeaderboardAroundPlayerResult result)` |
| 0.59 | `LeaderboardPanel_Clipboard.UpdateAllTime_MyScore` | `private void UpdateAllTime_MyScore(PlayFab.ClientModels.GetLeaderboardAroundPlayerResult result)` |
| 0.59 | `LeaderboardPanel_Clipboard.UpdateMonthly_MyScore` | `private void UpdateMonthly_MyScore(PlayFab.ClientModels.GetLeaderboardAroundPlayerResult result)` |
| 0.59 | `LeaderboardTotalTimePanel_Clipboard.UpdateCrate_MyScore` | `private void UpdateCrate_MyScore(PlayFab.ClientModels.GetLeaderboardAroundPlayerResult result)` |
| 0.59 | `LeaderboardTotalTimePanel_Clipboard.UpdateRacing_MyScore` | `private void UpdateRacing_MyScore(PlayFab.ClientModels.GetLeaderboardAroundPlayerResult result)` |
| 0.59 | `RaceSpline.Spawn10Gates` | `private void Spawn10Gates()` |
| 0.59 | `RaceSpline.Spawn20Gates` | `private void Spawn20Gates()` |
| 0.59 | `RaceSpline.Spawn30Gates` | `private void Spawn30Gates()` |
| 0.59 | `RaceSpline.SpawnBarrier` | `private void SpawnBarrier()` |
| 0.59 | `RaceSpline.SpawnGate` | `private void SpawnGate()` |
| 0.59 | `RaceSpline.SpawnNGates` | `private void SpawnNGates(int count)` |
| 0.59 | `UnlockableEquipper.DelayedCockpitUnlockFeedback` | `private void DelayedCockpitUnlockFeedback()` |
| 0.59 | `Clipboard_Menu.OnOpenLevelSelect` | `private void OnOpenLevelSelect()` |
| 0.59 | `Clipboard_Menu.OnSelectLevel1` | `private void OnSelectLevel1()` |
| 0.59 | `LevelData.OnChangeLevelName` | `private void OnChangeLevelName()` |
| 0.56 | `LeaderboardPanel.GoToLevelSelect` | `private void GoToLevelSelect()` |
| 0.56 | `OculusSampleFramework.OVROverlaySample.SimulateLevelLoad` | `private void SimulateLevelLoad()` |
| 0.55 | `LeaderboardDebug.ScoreValueToLog` | `public static string ScoreValueToLog(ScoreValue scoreValue)` |
| 0.55 | `WorldState.ValidateSpawnPosition(GameObject)` | `public System.Collections.IEnumerator ValidateSpawnPosition(UnityEngine.GameObject go)` |
| 0.55 | `WorldState.ValidateSpawnPosition(Obstacle)` | `public System.Collections.IEnumerator ValidateSpawnPosition(Obstacle obstacle)` |
| 0.55 | `Assets.SoundCutter.Scripts.Utils.SoundWaveUtils.DrawWaveForm(AudioClip,int,int,Color,Color,int,int)` | `public static UnityEngine.Texture2D DrawWaveForm(UnityEngine.AudioClip clip, int width, int height, UnityEngine.Color waveColor, UnityEngine.Color waveBackColor, int samplesStep, int channelIndex)` |
| 0.55 | `Assets.SoundCutter.Scripts.Utils.SoundWaveUtils.DrawWaveForm(AudioClipData,int,int,Color,Color,int,int)` | `public static UnityEngine.Texture2D DrawWaveForm(Assets.SoundCutter.Scripts.AudioClipData clipData, int width, int height, UnityEngine.Color waveColor, UnityEngine.Color waveBackColor, int samplesStep, int channelIndex)` |
| 0.55 | `UnlockableManager.TryUnlockUnlockable` | `public static void TryUnlockUnlockable(Unlockable unlockable)` |
| 0.54 | `LimpetPool.SpawnInst` | `private SpinStopperLimpet SpawnInst()` |
| 0.54 | `UnlockablePickup.UnlockFeedback` | `private System.Collections.IEnumerator UnlockFeedback()` |
| 0.52 | `StatManager.HasCompletedAnyMainCrateLevel` | `public static bool HasCompletedAnyMainCrateLevel()` |
| 0.52 | `StatManager.IsValidLevel` | `public static bool IsValidLevel(string levelName)` |
| ... | 17 more | |

## signal (32)

| score | id | signature |
|---|---|---|
| 0.45 | `BindingPanelToggler.onChangeStateAny` | (UnityEvent field) |
| 0.45 | `CockpitPhysicsObject.onHoovered` | (UnityEvent field) |
| 0.45 | `DelayedCallbacker.onDelayFinished` | (UnityEvent field) |
| 0.45 | `FixFullScreenResolution.onChangeResolution` | (UnityEvent field) |
| 0.45 | `OnShipTrigger.onMetRequirements` | (UnityEvent field) |
| 0.45 | `OnShipTrigger.onUnmetRequirements` | (UnityEvent field) |
| 0.45 | `Pixelplacement.StateMachine.OnFirstStateEntered` | (UnityEvent field) |
| 0.45 | `Pixelplacement.StateMachine.OnFirstStateExited` | (UnityEvent field) |
| 0.45 | `Pixelplacement.StateMachine.OnLastStateEntered` | (UnityEvent field) |
| 0.45 | `Pixelplacement.StateMachine.OnLastStateExited` | (UnityEvent field) |
| 0.45 | `PushSwitch.onButtonDown` | (UnityEvent field) |
| 0.45 | `PushSwitch.onButtonToggle` | (UnityEvent field) |
| 0.45 | `PushSwitch.onButtonUp` | (UnityEvent field) |
| 0.45 | `Recenter.onRecenter` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetAudioSettings` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetControlBinds` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetControlExtras` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetDifficultyOnly` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetGeneralSettings` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetGraphicsSettings` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetPS5HOTAS` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetRandomnessSettings` | (UnityEvent field) |
| 0.45 | `ResetControlsToDefault.onResetVignetteOnly` | (UnityEvent field) |
| 0.45 | `Rewired.UI.ControlMapper.ControlMapper._onInputPollingEnded` | (UnityEvent field) |
| 0.45 | `Rewired.UI.ControlMapper.ControlMapper._onInputPollingStarted` | (UnityEvent field) |
| 0.45 | `Rewired.UI.ControlMapper.ControlMapper._onScreenClosed` | (UnityEvent field) |
| 0.45 | `Rewired.UI.ControlMapper.ControlMapper._onScreenOpened` | (UnityEvent field) |
| 0.45 | `SpinStopperLimpet.onLimpetAttach` | (UnityEvent field) |
| 0.45 | `TransitionVisuals.onChangeShip` | (UnityEvent field) |
| 0.45 | `UpDownMomentary.onValueEdit` | (UnityEvent field) |
| 0.45 | `UpDownMomentary.onValueEditEnd` | (UnityEvent field) |
| 0.45 | `UpDownScale.onValueChange` | (UnityEvent field) |

## status (2)

| score | id | signature |
|---|---|---|
| 0.62 | `SpinStopperLimpet.DoSlowDown` | `private System.Collections.IEnumerator DoSlowDown()` |
| 0.50 | `ExtensionMethods.DistanceSlow` | `public static float DistanceSlow(UnityEngine.AI.NavMeshPath path)` |

## ui (72)

| score | id | signature |
|---|---|---|
| 0.78 | `BindingPanelToggler.OnCloseMenu` | `public void OnCloseMenu()` |
| 0.78 | `BindingPanelToggler.OnPressDeployLevelSelectPanel` | `public void OnPressDeployLevelSelectPanel()` |
| 0.78 | `BindingPanelToggler.OnPressMenu` | `public void OnPressMenu(BindingPanelToggler.PanelMenu menu)` |
| 0.78 | `DropdownSample.OnButtonClick` | `public void OnButtonClick()` |
| 0.78 | `Rewired.Demos.PlayerPointerEventHandlerExample.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.78 | `TMPro.Examples.TMP_TextSelector_B.OnPointerClick` | `public void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.73 | `Rewired.UI.ControlMapper.CustomButton.OnPointerClick` | `public override void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)` |
| 0.72 | `MoviePlayerSampleControls.OnPlayPauseClicked` | `private void OnPlayPauseClicked()` |
| 0.72 | `Rewired.Demos.ControlRemappingDemo1.HandleMenuControl` | `private void HandleMenuControl()` |
| 0.70 | `MoviePlayerSample.Pause` | `public void Pause()` |
| 0.68 | `AirCleanser.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `AirCleanser.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `CanTab.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `CanTab.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `DockerLicenseInteractable.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `DockerLicenseInteractable.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `Joystick.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `Joystick.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `PullHandbrake.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `PullHandbrake.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `PullHandle.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `PullHandle.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `PushSwitch.OnSelectEntered_MANUAL` | `public void OnSelectEntered_MANUAL(XRHandInteractor _hand)` |
| 0.68 | `PushSwitch.OnSelectExited_MANUAL` | `public void OnSelectExited_MANUAL(XRHandInteractor _hand)` |
| 0.68 | `RecksiCan.OnSelectEntered` | `public void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.68 | `RecksiCan.OnSelectExited` | `public void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.68 | `Rewired.UI.ControlMapper.ScrollRectSelectableChild.OnSelect` | `public void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.68 | `Rewired.UI.ControlMapper.UIElementInfo.OnSelect` | `public void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.67 | `MainMenuVoid.DoPreMenuLogic` | `private System.Collections.IEnumerator DoPreMenuLogic()` |
| 0.65 | `Rewired.UI.ControlMapper.ControlMapper._onPopupWindowClosed` | (UnityEvent field) |
| 0.65 | `Rewired.UI.ControlMapper.ControlMapper._onPopupWindowOpened` | (UnityEvent field) |
| 0.64 | `AudioSliderEntryWidget.DelayedVolumeDownPopup` | `private void DelayedVolumeDownPopup()` |
| 0.64 | `AudioSliderEntryWidget.DelayedVolumeUpPopup` | `private void DelayedVolumeUpPopup()` |
| 0.64 | `DeadzoneSlider.DelayedDownPopup` | `private void DelayedDownPopup()` |
| 0.64 | `DeadzoneSlider.DelayedUpPopup` | `private void DelayedUpPopup()` |
| 0.64 | `HapticSliderMenu.DelayedDownPopup` | `private void DelayedDownPopup()` |
| 0.64 | `HapticSliderMenu.DelayedUpPopup` | `private void DelayedUpPopup()` |
| 0.64 | `HeadHapticSliderMenu.DelayedDownPopup` | `private void DelayedDownPopup()` |
| 0.64 | `HeadHapticSliderMenu.DelayedUpPopup` | `private void DelayedUpPopup()` |
| 0.64 | `PassthroughStyler.ShowFullMenu` | `private void ShowFullMenu(bool doShow)` |
| 0.64 | `ResetControlsToDefault.PopupConfirmButton` | `private void PopupConfirmButton()` |
| 0.64 | `Rewired.Demos.PlayerMouseSpriteExample.CreateClickEffect` | `private void CreateClickEffect(UnityEngine.Color color)` |
| 0.64 | `Rewired.UI.ControlMapper.ControlMapper.SubscribeMenuControlInputEvents` | `private void SubscribeMenuControlInputEvents()` |
| 0.64 | `Rewired.UI.ControlMapper.ControlMapper.UnsubscribeMenuControlInputEvents` | `private void UnsubscribeMenuControlInputEvents()` |
| 0.64 | `UpDownScale.DelayedDownPopup` | `private void DelayedDownPopup()` |
| 0.64 | `UpDownScale.DelayedUpPopup` | `private void DelayedUpPopup()` |
| 0.63 | `PlayFabCustomEvents.OnProcGenSelectEnvironments` | `public void OnProcGenSelectEnvironments(System.Collections.Generic.List<string> envs)` |
| 0.63 | `Rewired.UI.ControlMapper.CustomButton.OnSelect` | `public override void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.63 | `Rewired.UI.ControlMapper.CustomSlider.OnSelect` | `public override void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.63 | `Rewired.UI.ControlMapper.CustomToggle.OnSelect` | `public override void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)` |
| 0.62 | `BuyFullGameMenu.OnPressBuyGameButton` | `private System.Collections.IEnumerator OnPressBuyGameButton()` |
| 0.62 | `Rewired.Demos.ControlRemappingDemo1.DialogResultCallback` | `private void DialogResultCallback(int queueActionId, Rewired.Demos.ControlRemappingDemo1.UserResponse response)` |
| 0.62 | `Rewired.Demos.ControlRemappingDemo1.ShowDialog` | `private void ShowDialog()` |
| 0.62 | `Rewired.Demos.FallbackJoystickIdentificationDemo.DrawDialogWindow` | `private void DrawDialogWindow(int windowId)` |
| 0.62 | `UnlockablesMenu.OnSelectWidget` | `private void OnSelectWidget(int index)` |
| 0.62 | `VisualHand.OnEnterMode_CanTab` | `private void OnEnterMode_CanTab()` |
| 0.62 | `VisualHand.OnExitMode_CanTab` | `private void OnExitMode_CanTab()` |
| 0.62 | `VisualHand.OnSelectEntered` | `private void OnSelectEntered(UnityEngine.XR.Interaction.Toolkit.SelectEnterEventArgs args)` |
| 0.62 | `VisualHand.OnSelectExited` | `private void OnSelectExited(UnityEngine.XR.Interaction.Toolkit.SelectExitEventArgs args)` |
| 0.62 | `VisualHand.OnUpdateMode_CanTab` | `private void OnUpdateMode_CanTab()` |
| ... | 12 more | |

