# GameCreator.Runtime.Characters API Reference

**Namespace:** `GameCreator.Runtime.Characters`

The Characters system is a full-featured character controller framework supporting third-person, first-person, point-and-click, and tank controls. It follows a modular **Kernel** architecture where movement, driving, facing, animation, and player input are swappable units.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           Character (MonoBehaviour)                       │
│                                                                           │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │                       CharacterKernel                                 │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │ │
│  │  │ IUnit    │ │ IUnit    │ │ IUnit    │ │ IUnit    │ │ IUnit    │  │ │
│  │  │ Player   │ │ Motion   │ │ Driver   │ │ Facing   │ │ Animim   │  │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘  │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌─────┐│
│  │ Busy │ │Combat│ │Jump  │ │Dash  │ │Props │ │Foot- │ │Rag-  │ │ IK  ││
│  │      │ │      │ │      │ │      │ │      │ │steps │ │doll  │ │     ││
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └─────┘│
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │  AnimimGraph (Playables)  │  Interaction  │  InverseKinematics      │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Main Component

### `Character : MonoBehaviour, ISpatialHash`
- **File:** `Components/Character.cs`
- **The core character component.** Composes the kernel, animation graph, and all feature modules.
- **Properties:**
  - `bool IsPlayer` — Whether this is the player character. Setting it fires `EventChangeToPlayer`/`EventChangeToNPC`.
  - `bool IsDead` — Death state. Setting it fires `EventDie`/`EventRevive`.
  - `TimeMode Time` — Time mode for updates.
  - `CharacterKernel Kernel` — The movement/input kernel.
  - `AnimimGraph AnimimGraph` — Animation playable graph.
  - `InverseKinematics IK` — IK system.
  - `Interaction Interaction` — Interaction system.
  - `Footsteps Footsteps` — Footstep detection.
  - `Ragdoll Ragdoll` — Ragdoll control.
  - `Props Props` — Prop attachment.
  - `Combat Combat` — Combat system.
  - `Jump Jump` — Jump ability.
  - `Dash Dash` — Dash ability.
  - `Busy Busy` — Busy/lock state.
  - `PlayableGraph AnimationGraph` — The animation graph.
  - `StatesOutput States` — Animation states output.
  - `GesturesOutput Gestures` — Gesture animations output.
  - `IUnitPlayer Player` → Kernel.Player
  - `IUnitMotion Motion` → Kernel.Motion
  - `IUnitDriver Driver` → Kernel.Driver
  - `IUnitFacing Facing` → Kernel.Facing
  - `IUnitAnimim Animim` → Kernel.Animim
  - `Vector3 Eyes` — Head position.
  - `Vector3 Crown` — Top of character.
  - `Vector3 Feet` — Bottom of character.
- **Events:**
  - `EventEnable`, `EventDisable`, `EventDestroy`
  - `EventBeforeUpdate`, `EventAfterUpdate`
  - `EventBeforeLateUpdate`, `EventAfterLateUpdate`
  - `EventBeforeFixedUpdate`, `EventAfterFixedUpdate`
  - `EventDie`, `EventRevive`
  - `EventLand(float velocity)`, `EventJump(float force)`
  - `EventBeforeChangeModel`, `EventAfterChangeModel`
  - `EventChangeToPlayer`, `EventChangeToNPC`
- **Methods:**
  - `GameObject ChangeModel(GameObject prefab, ChangeOptions options)` — Swap the 3D model at runtime.
  - `void OnLand(float velocity)` — Callback for landing.
  - `void OnJump(float force)` — Callback for jumping.

---

## Kernel System (`Systems/Kernel/`)

### `ICharacterKernel`
- **File:** `Systems/Kernel/Interfaces/ICharacterKernel.cs`
- **Interface** for character kernels.

### `IKernelPreset`
- **File:** `Systems/Kernel/Interfaces/IKernelPreset.cs`
- **Interface** for kernel presets (factory for all 5 units).

### `CharacterKernel : ICharacterKernel`
- **File:** `Systems/Kernel/CharacterKernel.cs`
- **Default kernel implementation.** Holds 5 swappable units.
- **Properties:**
  - `IUnitPlayer Player`
  - `IUnitMotion Motion`
  - `IUnitDriver Driver`
  - `IUnitFacing Facing`
  - `IUnitAnimim Animim`
- **Methods:**
  - `void ChangePreset(Character character, IKernelPreset preset)` — Swap all units.
  - `void ChangePlayer/Motion/Driver/Facing/Animim(Character, TUnit*)` — Swap individual unit.
- **Events:**
  - `EventChangePlayer`, `EventChangeMotion`, `EventChangeDriver`, `EventChangeFacing`, `EventChangeAnimim`

### `KernelPreset3DController`
- **File:** `Systems/Kernel/Presets/KernelPreset3DController.cs`
- **Default preset** for 3D character controller.

---

## Unit Interfaces (`Systems/Interfaces/`)

### `IUnitCommon`
- **File:** `Systems/Interfaces/IUnitCommon.cs`
- **Base interface** for all kernel units.
- **Methods:** `OnStartup`, `AfterStartup`, `OnDispose`, `OnEnable`, `OnDisable`, `OnUpdate`, `OnFixedUpdate`, `OnDrawGizmos`
- **Properties:** `ForcePlayer`, `ForceMotion`, `ForceDriver`, `ForceFacing`, `ForceAnimim` — Type constraints.

### `IUnitPlayer : IUnitCommon`
- **File:** `Systems/Interfaces/IUnitPlayer.cs`
- **Player input unit.** Handles input processing.

### `IUnitMotion : IUnitCommon`
- **File:** `Systems/Interfaces/IUnitMotion.cs`
- **Motion unit.** Handles movement mechanics.

### `IUnitDriver : IUnitCommon`
- **File:** `Systems/Interfaces/IUnitDriver.cs`
- **Driver unit.** Handles physics/character controller movement.

### `IUnitFacing : IUnitCommon`
- **File:** `Systems/Interfaces/IUnitFacing.cs`
- **Facing unit.** Handles rotation/movement direction.

### `IUnitAnimim : IUnitCommon`
- **File:** `Systems/Interfaces/IUnitAnimim.cs`
- **Animim unit.** Handles animation.

### `ISubunit`
- **File:** `Systems/Interfaces/ISubunit.cs`
- **Interface** for motion subunits (sub-behaviors within motion).

---

## Unit Implementations (`Systems/Units/`)

### `TUnit` (abstract)
- **File:** `Systems/Units/TUnit.cs`
- **Abstract base** for all units.

### Player Units (`Systems/Units/Player/`)

| Class | File | Description |
|---|---|---|
| `TUnitPlayer` | `TUnitPlayer.cs` | Abstract base for player units |
| `UnitPlayer` | `UnitPlayer.cs` | Base player input |
| `UnitPlayerDirectional` | `UnitPlayerDirectional.cs` | Directional input (WASD/analog) |
| `UnitPlayerFollowPointer` | `UnitPlayerFollowPointer.cs` | Point-and-click movement |
| `UnitPlayerPointClick` | `UnitPlayerPointClick.cs` | Mouse click to move |
| `UnitPlayerTank` | `UnitPlayerTank.cs` | Tank-style controls |

### Motion Units (`Systems/Units/Motion/`)

| Class | File | Description |
|---|---|---|
| `TUnitMotion` | `TUnitMotion.cs` | Abstract base for motion |
| `UnitMotionController` | `UnitMotionController.cs` | Default 3D motion controller |

**Motion Locomotion Types:**

| Class | File | Description |
|---|---|---|
| `TMotion` | `Motion/Locomotion/Base/TMotion.cs` | Abstract base for movement tasks |
| `TMotionTarget` | `Motion/Locomotion/Base/TMotionTarget.cs` | Movement toward a target |
| `MotionToDirection` | `Motion/Locomotion/MotionToDirection.cs` | Move in direction |
| `MotionToLocation` | `Motion/Locomotion/MotionToLocation.cs` | Move to position |
| `MotionToMarker` | `Motion/Locomotion/MotionToMarker.cs` | Move to marker |
| `MotionToTransform` | `Motion/Locomotion/MotionToTransform.cs` | Move to transform |
| `MotionFollow` | `Motion/Locomotion/MotionFollow.cs` | Follow a target |
| `MotionFollowData` | `Motion/Locomotion/Classes/MotionFollowData.cs` | Follow target configuration data |
| `MotionTransient` | `Motion/Locomotion/Transients/MotionTransient.cs` | Temporary movement override |

**Motion Subunits:**

| Class | File | Description |
|---|---|---|
| `MotionAcceleration` | `Subunits/MotionAcceleration.cs` | Acceleration/deceleration |
| `MotionDash` | `Subunits/MotionDash.cs` | Dash ability |
| `MotionInteraction` | `Subunits/MotionInteraction.cs` | Interaction-driven movement |
| `MotionJump` | `Subunits/MotionJump.cs` | Jump ability |

### Driver Units (`Systems/Units/Driver/`)

| Class | File | Description |
|---|---|---|
| `TUnitDriver` | `TUnitDriver.cs` | Abstract base |
| `UnitDriver` | `UnitDriver.cs` | Base driver |
| `UnitDriverController` | `UnitDriverController.cs` | Unity `CharacterController` driver |
| `UnitDriverNavmesh` | `UnitDriverNavmesh.cs` | NavMesh agent driver |
| `UnitDriverRigidbody` | `UnitDriverRigidbody.cs` | Rigidbody driver |

**Helpers:**
- `DriverControllerComponent` — Wraps `CharacterController`
- `DriverNavmeshAgentType`, `DriverNavmeshArea` — NavMesh configuration
- `DriverAdditionalTranslation` — Extra position offset
- `INavMeshTraverseLink` — Interface for NavMesh link traversal

### Facing Units (`Systems/Units/Facing/`)

| Class | File | Description |
|---|---|---|
| `TUnitFacing` | `TUnitFacing.cs` | Abstract base |
| `UnitFacing` | `UnitFacing.cs` | Base facing |
| `UnitFacingDirection` | `UnitFacingDirection.cs` | Face movement direction |
| `UnitFacingInputDirection` | `UnitFacingInputDirection.cs` | Face input direction |
| `UnitFacingObjectDirection` | `UnitFacingObjectDirection.cs` | Face toward object |
| `UnitFacingPivot` | `UnitFacingPivot.cs` | Pivot rotation |
| `UnitFacingPivotDelayed` | `UnitFacingPivotDelayed.cs` | Delayed pivot |
| `UnitFacingPointer` | `UnitFacingPointer.cs` | Face pointer/mouse |
| `UnitFacingTank` | `UnitFacingTank.cs` | Tank rotation |
| `UnitFacingTarget` | `UnitFacingTarget.cs` | Face toward target |

**Helper:** `FacingLayer` — Composable facing layers.

### Animim Units (`Systems/Units/Animim/`)

| Class | File | Description |
|---|---|---|
| `TUnitAnimim` | `TUnitAnimim.cs` | Abstract base |
| `UnitAnimimKinematic` | `UnitAnimimKinematic.cs` | Kinematic animation |

**Helper:** `AnimimAnimatorProxy` — Animator event proxy.

### Axonometry (`Systems/Units/Shared/Axonometry/`)

| Class | File | Description |
|---|---|---|
| `IAxonometry` | `IAxonometry.cs` | Interface for axonometric projection |
| `TAxonometry` | `TAxonometry.cs` | Abstract base |
| `Axonometry` | `Axonometry.cs` | Default (no projection) |
| `AxonometryNone` | `AxonometryNone.cs` | Standard 3D |
| `AxonometryIsometric4Cardinal` | `AxonometryIsometric4Cardinal.cs` | Isometric 4-cardinal |
| `AxonometryIsometric4Ordinal` | `AxonometryIsometric4Ordinal.cs` | Isometric 4-ordinal |
| `AxonometryIsometric8Directions` | `AxonometryIsometric8Directions.cs` | Isometric 8-dir |
| `AxonometrySideScrollXY` | `AxonometrySideScrollXY.cs` | Side-scroll XY |
| `AxonometrySideScrollYZ` | `AxonometrySideScrollYZ.cs` | Side-scroll YZ |

---

## Feature Modules

### `Busy`
- **File:** `Features/Busy/Busy.cs`
- **Locks character actions.** Tracks which body parts are busy (Arms, LeftArm, RightArm, Legs, LeftLeg, RightLeg).
- **Properties:**
  - `bool AreArms`, `bool IsLeftArm`, `bool IsRightArm`, `bool AreLegs`, `bool IsLeftLeg`, `bool IsRightLeg`
  - `bool IsAvailable` — All parts free.
  - `bool IsBusy` — Any part busy.
- **Methods:**
  - `void MakeBusy(Busy.Limb limbs)` — Lock limbs.
  - `void MakeAvailable(Busy.Limb limbs)` — Unlock limbs.
  - `void AddTimeBusy(Busy.Limb limbs, float time)` — Lock for duration.

### `Combat`
- **File:** `Features/Combat/Combat.cs`
- **Combat system.** Manages defense, invincibility, targets, blocking, poise, weapons, munitions, stances.
- **Properties:**
  - `float MaximumDefense` / `float CurrentDefense` — Defense pool.
  - `Invincibility Invincibility` — Invincibility state.
  - `Targets Targets` — Target management.
  - `Block Block` — Blocking state.
  - `Poise Poise` — Poise/stagger system.
  - `Weapon[] Weapons` — Equipped weapons.
  - `IMunition[] Munitions` — Ammunition.
  - `IStance[] Stances` — Combat stances.
  - `IWeapon CurrentWeapon` — Active weapon.
- **Events:** `EventDefenseChange`, `EventBlock`, `EventParry`, `EventPoiseBreak`
- **Methods:**
  - `void Equip(IWeapon weapon, int layer)` — Equip a weapon.
  - `void Unequit(IWeapon weapon)` — Unequip.
  - `void SetMunition(int id, IMunition munition)` — Set ammo.
  - `IMunition GetMunition(int id)` — Get ammo.
  - `void SetStance(int id, IStance stance)` — Set stance.
  - `IStance GetStance(int id)` — Get stance.
  - `Target GetTarget(int index)` / `Target GetTargetsClosest(Character)` — Targeting.

#### Combat Sub-types

| Type | File(s) |
|---|---|
| `Invincibility` | `Invincibility.cs` |
| `Targets`, `CycleTargets`, `CycleTargetsClosest/Direction/Next/Previous` | `Targets/*.cs` |
| `Block` | `Block.cs` |
| `Poise` | `Poise.cs` |
| `Weapon` | `Weapon.cs` |
| `IWeapon`, `TWeapon` | `Weapons/*.cs` |
| `IMunition`, `Munition`, `TMunitionValue` | `Munition/*.cs` |
| `IStance`, `TStance` | `Stances/*.cs` |
| `IShield`, `ShieldInput`, `ShieldOutput`, `BlockType` | `Shields/*.cs` |
| `Reaction`, `IReaction`, `ReactionInput/Output`, `ReactionDirection/Rotation`, `ReactionItem/Animations/List` | `Reactions/*.cs` |

### `Dash`
- **File:** `Features/Dash/Dash.cs`
- **Dash movement ability.**
- **Properties:** `int CurrentDashes`, `int MaxDashes`, `float Cooldown`, `float DashDuration`, `float DashSpeed`
- **Methods:** `bool CanDash()`, `Task Dash()` — Execute dash.

### `Footsteps`
- **File:** `Features/Footsteps/Footsteps.cs`
- **Footstep detection and sound system.**
- **Properties:**
  - `Footstep[] Feet` — Foot bone definitions.
  - `GameObject LastFootstep` — Last detected ground object.
  - `bool IsActive` — Detection enabled.
- **Methods:**
  - `void ChangeFootstepSounds(MaterialSoundsAsset)` — Swap footstep sounds.
  - `void PlayFootstep()` — Manually trigger footstep.
- **Detectors:**
  - `FootstepDetectorBase` (abstract base)
  - `FootstepDetectorAnimationCurves` — Animation curve-based.
  - `FootstepDetectorFulcrum` — Fulcrum-based.
  - `Footprint` — Footprint data.

### `Interaction`
- **File:** `Features/Interaction/Interaction.cs`
- **Interaction system.** Manages how characters interact with objects.
- **Properties:** `InteractionMode Mode` — Active interaction mode.
- **Modes:**
  - `TInteractionMode` (abstract)
  - `InteractionMode` (base)
  - `InteractionModeNearCharacter` — Nearest to character.
  - `InteractionModeScreenCenter` — Screen center.
  - `InteractionModeScreenCursor` — Cursor position.
- **Components:** `InteractionTracker` — Tracks interactive targets.
- **Data:** `IInteractive`, `SpatialHashInteractions`

### `Jump`
- **File:** `Features/Jump/Jump.cs`
- **Jump ability.**
- **Properties:** `bool CanJump`, `float JumpForce`, `bool IsJumping`, `bool IsFromGround`, `float AirborneSince`, `float AirbornePrevious`, `int AirborneTimes`

### `Props`
- **File:** `Features/Props/Props.cs`
- **Prop attachment system.** Characters can hold/equip props.
- **Properties:** `IProp[] PropsList` — All attached props.
- **Methods:**
  - `bool Attach(PropPrefab prefab, Bone bone)` — Attach prop to bone.
  - `bool Attach(PropInstance instance, Bone bone)` — Attach existing instance.
  - `PropInstance Detach(int propId)` — Detach prop.
  - `PropSkin PutOn(GameObject skin, Bone bone)` — Put on skin prop.
  - `void TakeOff(int propId)` — Remove skin prop.
- **Types:** `Armature`, `IProp`, `PropInstance`, `PropPrefab`, `PropSkin`

### `Ragdoll`
- **File:** `Features/Ragdoll/Ragdoll.cs`
- **Ragdoll control.** Manages switching between animated and physics-driven body.
- **Properties:** `bool IsRagdoll`, `TRagdollSystem System` — Active ragdoll system.
- **Methods:** `void StartRagdoll()`, `void RecoverRagdoll()`
- **Systems:**
  - `TRagdollSystem` (abstract)
  - `RagdollDefault` — Full ragdoll with bone snapshots.
  - `RagdollNone` — No ragdoll.

### `Skeleton`
- **File:** `Features/Skeleton/Skeleton.cs`
- **ScriptableObject** defining character physics body (collision volumes per bone).
- **Properties:** `PhysicsMaterial Material`, `CollisionDetectionMode CollisionDetection`
- **Methods:** `GameObject[] Refresh(Character)` — Rebuild collision volumes.
- **Sub-types:**
  - **Bones:** `Bone`, `IBone`
  - **Volumes:** `Volumes`, `IVolume`, `TVolume`, `VolumeBox`, `VolumeCapsule`, `VolumeSphere`
  - **Joints:** `IJoint`, `JointCharacter`, `JointConfigurable`, `JointNone`, `SpringLimit`, `TetherLimit`
  - **Utils:** `BoneRack`, `SkeletonBuilder` (with builder methods for all body parts)

### Animation (`Features/Animim/`) — Namespace `GameCreator.Runtime.Characters.Animim`

#### `AnimimGraph`
- **File:** `AnimimGraph.cs`
- **Animation playable graph** (using `PlayableGraph`).
- **Properties:** `StatesOutput States`, `GesturesOutput Gestures`, `Phases Phases`, `Animator Animator`
- **Methods:** `void MannequinPosition/Rotation/Scale` — Apply mannequin transforms.

#### State System
| Class | File |
|---|---|
| `IState` | `Assets/Base/IState.cs` |
| `State` | `Assets/Base/State.cs` |
| `StateOverrideAnimator` | `Assets/Base/StateOverrideAnimator.cs` |
| `StateAnimation` | `Assets/StateAnimation.cs` |
| `StateBasicLocomotion` | `Assets/StateBasicLocomotion.cs` |
| `StateCompleteLocomotion` | `Assets/StateCompleteLocomotion.cs` |
| `StateData` | `States/StateData.cs` | Runtime data container holding clip refs, transitions, blend params |
| `StatePlayableBehaviour` | `States/StatePlayableBehaviour.cs` | PlayableBehaviour that drives state animation playback |

**State Assets:** `AirborneDirectional`, `AirborneSingle`, `AirborneVertical`, `EntryAnimationClip`, `ExitAnimationClip`, `Locomotion16Points/8Points/Single`, `LocomotionProperties`

#### Gesture System
| Class | File |
|---|---|
| `GesturePlayableBehaviour` | `Gestures/GesturePlayableBehaviour.cs` |
| `GesturesOutput` | `Gestures/GesturesOutput.cs` |

#### Configs
| Class | File |
|---|---|
| `IConfig` | `Configs/IConfig.cs` |
| `ConfigState` | `Configs/ConfigState.cs` |
| `ConfigGesture` | `Configs/ConfigGesture.cs` |

#### Enums
- `BlendMode` — Animation blend mode.

#### Shared
| Class | File |
|---|---|
| `TAnimimOutput` | `Shared/TAnimimOutput.cs` |
| `TAnimimPlayableBehaviour` | `Shared/TAnimimPlayableBehaviour.cs` |

### Inverse Kinematics (`Features/IK/`) — Namespace `GameCreator.Runtime.Characters.IK`

#### `InverseKinematics`
- **File:** `Shared/InverseKinematics.cs`
- **IK system manager.**

**IK Infrastructure:**

| Class | File | Description |
|---|---|---|
| `RigLayers` | `Shared/Rigs/RigLayers.cs` | Manages ordered collection of active IK rig layers |

#### Rig Types (`Systems/Units/Rigs/`)

| Rig | File | Description |
|---|---|---|
| `TRig` | `Rigs/TRig.cs` | Abstract base |
| `TRigAnimatorIK` | `Rigs/TRigAnimatorIK.cs` | Unity Animator IK |
| `RigAimTowards` | `Rigs/RigAim/RigAimTowards.cs` | Aim toward target |
| `RigAlignGround` | `Rigs/RigAlignGround/RigAlignGround.cs` | Align to ground slope |
| `RigBreathing` | `Rigs/RigBreathing/RigBreathing.cs` | Breathing animation |
| `RigFeetPlant` | `Rigs/RigFeetPlant/RigFeetPlant.cs` | Foot planting |
| `FootPlant` | `Rigs/RigFeetPlant/FootPlant.cs` | Per-foot plant settings (weight, raycast distance) |
| `RigLean` | `Rigs/RigLean/RigLean.cs` | Body leaning |
| `LeanSection` | `Rigs/RigLean/LeanSection.cs` | Per-section lean parameters (upper/lower body) |
| `RigLookTo` | `Rigs/RigLookTo/RigLookTo.cs` | Look-at target |
| `RigTwitching` | `Rigs/RigTwitching/RigTwitching.cs` | Random twitching |

**Look sub-types:** `ILookTo`, `LookToPosition`, `LookToTransform`, `LookSection`

#### Solvers
| Class | File |
|---|---|
| `TwoBoneSolver` | `Solvers/TwoBoneSolver.cs` |
| `TwoBoneData` | `Solvers/TwoBoneData.cs` |

### `Phases`
- **File:** `Features/Phases/Phases.cs`
- **Phase system** — marks animation phases (e.g., attack windup, strike, recovery). Individual `Phase` (`Features/Phases/Phase.cs`) defines a single phase marker with timing and events.

---

## Handles (`Handles/`)

| Class | File | Description |
|---|---|---|
| `Handle` | `ScriptableObjects/Handle.cs` | ScriptableObject handle definition |
| `HandleField` | `Classes/HandleField.cs` | Serialized handle reference |
| `HandleResult` | `Classes/HandleResult.cs` | Handle evaluation result |
| `HandleItem` | `Entries/HandleItem.cs` | Single handle item |
| `HandleList` | `Entries/HandleList.cs` | List of handles |

---

## Data Structures

### `SpatialHashCharacters`
- **File:** `DataStructures/SpatialHashCharacters.cs`
- **Spatial hash** for efficient character proximity queries. Extends the common `SpatialHash`.

---

## Properties (`Properties/Get/Types/`)

**Bool:**
- `GetBoolCharacterCanJump`, `GetBoolCharacterIsAlive`, `GetBoolCharacterIsDead`, `GetBoolCharacterIsPlayer`

**Direction:**
- `GetDirectionCharactersFacing`, `GetDirectionCharactersInput`, `GetDirectionCharactersLocalInput`, `GetDirectionCharactersMoving`

**Float (Decimal):**
- `GetDecimalCharacterDefenseCurrent/Maximum/Ratio`, `GetDecimalCharacterHeight/Radius`, `GetDecimalCharactersAngularSpeed/CurrentVelocity/JumpForce/LinearSpeed`, etc.

**GameObject:**
- `GetGameObjectCharacterModel`, `GetGameObjectCharactersBone`, `GetGameObjectCharactersIKLookTarget`, `GetGameObjectCharactersInstance`, `GetGameObjectCharactersInteraction`, `GetGameObjectCharactersLastFootstep/LastPropAttached/LastPropDetached` (and prefab variants), `GetGameObjectCharacterTarget`, `GetGameObjectPlayer`

**Position:**
- `GetPositionCharacter`, `GetPositionCharacterBone`, `GetPositionCharacterBottom/Top`

**Rotation:** `GetRotationCharacter`
**Scale:** `GetScaleCharacter`
