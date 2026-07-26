# GameCreator.Runtime.VisualScripting API Reference

**Namespace:** `GameCreator.Runtime.VisualScripting`

The VisualScripting system provides a modular event-driven framework for game logic. It consists of **Events** (what triggers), **Conditions** (what checks), **Instructions** (what executes), **Triggers/Actions/Conditions/Hotspots** (MonoBehaviour hosts), and **Sequences** (timeline-based playback).

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Trigger (MonoBehaviour)            │
│  ┌──────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │  Event    │  │  Condition   │  │  Instruction   │ │
│  │ (fires)  │─▶│ (BranchList) │─▶│  List          │ │
│  └──────────┘  └──────────────┘  └────────────────┘ │
└─────────────────────────────────────────────────────┘

┌──────────────────────────────────────┐
│  Actions (MonoBehaviour)              │
│  ┌──────────────────────────────────┐│
│  │  InstructionList                 ││
│  └──────────────────────────────────┘│
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│  Conditions (MonoBehaviour)           │
│  ┌──────────────────────────────────┐│
│  │  BranchList                      ││
│  └──────────────────────────────────┘│
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│  Hotspot (MonoBehaviour)             │
│  ┌──────┐  ┌──────┐  ┌───────────┐  │
│  │ Spots│  │Event │  │Instr.List │  │
│  └──────┘  └──────┘  └───────────┘  │
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│  Sequence (serializable)             │
│  ┌──────────────────────────────────┐│
│  │ Track[]   ── Clip[]             ││
│  └──────────────────────────────────┘│
└──────────────────────────────────────┘
```

---

## Core Components (`Components/`)

### `BaseActions` (abstract)
- **File:** `Components/Base/BaseActions.cs`
- **Base MonoBehaviour** for components that execute instruction lists.
- **Methods:**
  - `abstract void Invoke(GameObject self = null)` — Execute instructions.
  - `async Task ExecInstructions()` — Run with empty args.
  - `async Task ExecInstructions(Args args)` — Run with custom args.
  - `void StopExecInstructions()` — Cancel execution.

### `Trigger : BaseActions, IPointerEnterHandler, IPointerExitHandler, ISelectHandler, IDeselectHandler, ISignalReceiver`
- **File:** `Components/Trigger.cs`
- **Primary host** for event-driven logic. Combines an Event, optional BranchList, and InstructionList.
- **Properties:**
  - `bool IsExecuting` — Whether currently executing.
- **Events:**
  - `event Action EventBeforeExecute`
  - `event Action EventAfterExecute`
- **Methods:**
  - `void Invoke(GameObject self = null)` — Fire execution.
  - `async Task Execute(Args args)` — Execute with args.
  - `async Task Execute(GameObject target)` — Execute with target.
  - `async Task Execute()` — Execute with null target.
  - `void Cancel()` — Stop execution.
  - `void RequireRigidbody()` — Ensure physics body exists.
  - `void OnReceiveCommand(CommandArgs args)` — Handle custom command.
  - `static void Reconfigure(Trigger trigger, Event triggerEvent, InstructionList instructions)` — Reconfigure trigger at runtime.
- **Unity Event Delegation:** Routes all MonoBehaviour lifecycle events (Awake, Start, Update, Physics, UI, Mouse, etc.) to the attached Event.

### `Actions : BaseActions`
- **File:** `Components/Actions.cs`
- **Simple host** for an InstructionList. No event/condition — manual invocation only.
- **Methods:**
  - `void Invoke(GameObject self = null)` — Fire execution.
  - `async Task Run()` — Execute instructions.
  - `async Task Run(Args args)` — Execute with args.
  - `void Cancel()` — Stop execution.

### `Conditions : BaseActions`
- **File:** `Components/Conditions.cs`
- **Host** for a BranchList. Evaluates conditions and runs associated instruction lists.
- **Methods:**
  - `void Invoke(GameObject self = null)` — Evaluate.

### `Hotspot : BaseActions`
- **File:** `Components/Hotspot.cs`
- **Interaction host.** Used with Spots to create interactive objects.
- **Methods:**
  - `void Invoke(GameObject self = null)` — Activate hotspot.

---

## Event System (`Events/`)

### `Event` (abstract)
- **File:** `Events/Event.cs`
- **Base class for all trigger events.** Provides a complete set of virtual lifecycle and physics callbacks.
- **Properties:**
  - `bool RequiresCollider` — Override to auto-add collider.
  - `Type RequiresComponent` — Override to auto-add component.
- **Callback Methods (all `protected internal virtual`):**
  - **Lifecycle:** `OnAwake`, `OnStart`, `OnEnable`, `OnDisable`, `OnDestroy`
  - **Update:** `OnUpdate`, `OnLateUpdate`, `OnFixedUpdate`
  - **Application:** `OnApplicationFocus`, `OnApplicationPause`, `OnApplicationQuit`
  - **Physics 3D:** `OnCollisionEnter3D`, `OnCollisionExit3D`, `OnCollisionStay3D`, `OnTriggerEnter3D`, `OnTriggerExit3D`, `OnTriggerStay3D`, `OnJointBreak3D`
  - **Physics 2D:** `OnCollisionEnter2D`, `OnCollisionExit2D`, `OnCollisionStay2D`, `OnTriggerEnter2D`, `OnTriggerExit2D`, `OnTriggerStay2D`, `OnJointBreak2D`
  - **Input:** `OnMouseDown`, `OnMouseUp`, `OnMouseUpAsButton`, `OnMouseEnter`, `OnMouseOver`, `OnMouseExit`, `OnMouseDrag`
  - **UI:** `OnPointerEnter`, `OnPointerExit`, `OnSelect`, `OnDeselect`
  - **Gizmos:** `OnDrawGizmos`, `OnDrawGizmosSelected`
  - **Custom:** `OnReceiveSignal`, `OnReceiveCommand`, `OnInteract`

### Event Base Types (`Events/Collection/`)

These abstract base types are used by concrete event implementations. They live alongside the concrete events in the Collection folder:

| Base Class | File | Used By |
|---|---|---|
| `TEventCharacter` | `Characters/Base/TEventCharacter.cs` | All character events (Die, Jump, Land, etc.) |
| `TEventButton` | `Input/TEventButton.cs` | Button input events |
| `TEventMouse` | `Input/TEventMouse.cs` | Mouse input events |
| `TEventTouch` | `Input/TEventTouch.cs` | Touch input events |
| `TEventValue` | `Input/TEventValue.cs` | Value-based input events |
| `TEventPhysics` | `Physics/TEventPhysics.cs` | Physics trigger/collision events |

### Built-in Events (`Events/Collection/`)

**Audio:**
| Event | File |
|---|---|
| `EventOnVolumeMasterChange` | `Audio/EventOnVolumeMasterChange.cs` |
| `EventOnVolumeMusicChange` | `Audio/EventOnVolumeMusicChange.cs` |
| `EventOnVolumeSFXChange` | `Audio/EventOnVolumeSFXChange.cs` |
| `EventOnVolumeSpeechChange` | `Audio/EventOnVolumeSpeechChange.cs` |
| `EventOnVolumeAmbientChange` | `Audio/EventOnVolumeAmbientChange.cs` |
| `EventOnVolumeUIChange` | `Audio/EventOnVolumeUIChange.cs` |

**Cameras:**
| Event | File |
|---|---|
| `EventOnCameraChange` | `Cameras/EventOnCameraChange.cs` |
| `EventOnCameraShotActivate` | `Cameras/EventOnCameraShotActivate.cs` |
| `EventOnCameraShotDeactivate` | `Cameras/EventOnCameraShotDeactivate.cs` |

**Characters:**
| Event | File |
|---|---|
| `EventCharacterInvincibility` | `Characters/EventCharacterInvincibility.cs` |
| `EventCharacterOnBecomeNPC` | `Characters/EventCharacterOnBecomeNPC.cs` |
| `EventCharacterOnBecomePlayer` | `Characters/EventCharacterOnBecomePlayer.cs` |
| `EventCharacterOnChangeModel` | `Characters/EventCharacterOnChangeModel.cs` |
| `EventCharacterOnDash` | `Characters/EventCharacterOnDash.cs` |
| `EventCharacterOnDefenseChange` | `Characters/EventCharacterOnDefenseChange.cs` |
| `EventCharacterOnDie` | `Characters/EventCharacterOnDie.cs` |
| `EventCharacterOnDodge` | `Characters/EventCharacterOnDodge.cs` |
| `EventCharacterOnJump` | `Characters/EventCharacterOnJump.cs` |
| `EventCharacterOnLand` | `Characters/EventCharacterOnLand.cs` |
| `EventCharacterOnPoiseBreak` | `Characters/EventCharacterOnPoiseBreak.cs` |
| `EventCharacterOnPoiseChange` | `Characters/EventCharacterOnPoiseChange.cs` |
| `EventCharacterOnRecoverRagdoll` | `Characters/EventCharacterOnRecoverRagdoll.cs` |
| `EventCharacterOnRevive` | `Characters/EventCharacterOnRevive.cs` |
| `EventCharacterOnStartRagdoll` | `Characters/EventCharacterOnStartRagdoll.cs` |
| `EventCharacterOnStep` | `Characters/EventCharacterOnStep.cs` |
| `EventCharacterOnTarget` | `Characters/EventCharacterOnTarget.cs` |

**Input:**
| Event | File |
|---|---|
| `EventOnCursorClick` | `Input/EventOnCursorClick.cs` |
| `EventOnInputButton` | `Input/EventOnInputButton.cs` |
| `EventOnInputFlick` | `Input/EventOnInputFlick.cs` |
| `EventOnTouch` | `Input/EventOnTouch.cs` |

**Interaction:**
| Event | File |
|---|---|
| `EventCharacterOnBlurInteractive` | `Interaction/EventCharacterOnBlurInteractive.cs` |
| `EventCharacterOnFocusInteractive` | `Interaction/EventCharacterOnFocusInteractive.cs` |
| `EventCharacterOnInteract` | `Interaction/EventCharacterOnInteract.cs` |

**Lifecycle:**
| Event | File |
|---|---|
| `EventOnAppFocus` | `Lifecycle/EventOnAppFocus.cs` |
| `EventOnAppPause` | `Lifecycle/EventOnAppPause.cs` |
| `EventOnAppQuit` | `Lifecycle/EventOnAppQuit.cs` |
| `EventOnBecomeInvisible` | `Lifecycle/EventOnBecomeInvisible.cs` |
| `EventOnBecomeVisible` | `Lifecycle/EventOnBecomeVisible.cs` |
| `EventOnDisable` | `Lifecycle/EventOnDisable.cs` |
| `EventOnEnable` | `Lifecycle/EventOnEnable.cs` |
| `EventOnFixedUpdate` | `Lifecycle/EventOnFixedUpdate.cs` |
| `EventOnInterval` | `Lifecycle/EventOnInterval.cs` |
| `EventOnInvoke` | `Lifecycle/EventOnInvoke.cs` |
| `EventOnLateUpdate` | `Lifecycle/EventOnLateUpdate.cs` |
| `EventOnStart` | `Lifecycle/EventOnStart.cs` |
| `EventOnUpdate` | `Lifecycle/EventOnUpdate.cs` |

**Logic:**
| Event | File |
|---|---|
| `EventOnHotspotActivate` | `Logic/EventOnHotspotActivate.cs` |
| `EventOnHotspotDeactivate` | `Logic/EventOnHotspotDeactivate.cs` |
| `EventOnReceiveSignal` | `Logic/EventOnReceiveSignal.cs` |

**Physics:**
| Event | File |
|---|---|
| `EventCollideWith` | `Physics/EventCollideWith.cs` |
| `EventCollideExitWith` | `Physics/EventCollideExitWith.cs` |
| `EventTriggerEnter` | `Physics/EventTriggerEnter.cs` |
| `EventTriggerEnterTag` | `Physics/EventTriggerEnterTag.cs` |
| `EventTriggerExit` | `Physics/EventTriggerExit.cs` |
| `EventTriggerExitTag` | `Physics/EventTriggerExitTag.cs` |
| `EventTriggerStay` | `Physics/EventTriggerStay.cs` |

**Storage:**
| Event | File |
|---|---|
| `EventOnDelete` | `Storage/EventOnDelete.cs` |
| `EventOnLoad` | `Storage/EventOnLoad.cs` |
| `EventOnSave` | `Storage/EventOnSave.cs` |

**UI:**
| Event | File |
|---|---|
| `EventUIOnHoverEnter` | `UI/EventUIOnHoverEnter.cs` |
| `EventUIOnHoverExit` | `UI/EventUIOnHoverExit.cs` |
| `EventUIOnSelect` | `UI/EventUIOnSelect.cs` |
| `EventUIOnDeselect` | `UI/EventUIOnDeselect.cs` |

**Variables:**
| Event | File |
|---|---|
| `EventOnVariableGlobalNameChange` | `Variables/EventOnVariableGlobalNameChange.cs` |
| `EventOnVariableGlobalListChange` | `Variables/EventOnVariableGlobalListChange.cs` |
| `EventOnVariableLocalNameChange` | `Variables/EventOnVariableLocalNameChange.cs` |
| `EventOnVariableLocalListChange` | `Variables/EventOnVariableLocalListChange.cs` |

---

## Condition System (`Conditions/`)

### `Condition` (abstract)
- **File:** `Conditions/Condition.cs`
- **Base class** for all conditions. Extends `TPolymorphicItem<Condition>`.
- **Properties:**
  - `string Title` → `"If {Summary}"` or `"Not {Summary}"`
- **Methods:**
  - `bool Check(Args args)` — Evaluate the condition (respects sign inversion).
  - `abstract bool Run(Args args)` — The actual condition logic.

### Condition Base Types (`Conditions/Collection/`)

| Base Class | File | Used By |
|---|---|---|
| `TConditionCharacter` | `Characters/TConditionCharacter.cs` | All character conditions |
| `TConditionMouse` | `Input/TConditionMouse.cs` | Mouse input conditions |

### `Branch`
- **File:** `Conditions/Branch.cs`
- **Serializable pair** of `Condition[]` + `InstructionList`. A branch executes its instruction list when its condition(s) pass.

### `BranchList`
- **File:** `Conditions/BranchList.cs`
- **Serializable list** of `Branch` objects. Evaluated sequentially.

### `ConditionList`
- **File:** `Conditions/ConditionList.cs`
- **Serializable list** of `Condition` objects. Extends `TPolymorphicList<Condition>`.

### `BranchResult`
- **File:** `Conditions/Helpers/BranchResult.cs`
- Enum-like result from branch evaluation.

### `CheckMode`
- **File:** `Conditions/Enums/CheckMode.cs`
- Enum for AND/OR checking modes.

### Built-in Conditions (`Conditions/Collection/`)

**Audio:** `ConditionAudioIsPlayAmbient`, `ConditionAudioIsPlayMusic`, `ConditionAudioIsPlaySoundEffect`, `ConditionAudioIsPlaySpeech`, `ConditionAudioIsPlaySpeechTarget`, `ConditionAudioIsPlayUI`

**Cameras:** `ConditionCameraShotActive`

**Characters:** ~30 conditions covering animation, busy, combat, interaction, navigation, properties, visuals (e.g., `ConditionCharacterIsHumanoid`, `ConditionCharacterIsAirborne`, `ConditionCharacterIsDead`, `ConditionCharacterIsPlayer`, `ConditionCharacterCanJump`, etc.)

**GameObjects:** `ConditionGameObjectActive`, `ConditionGameObjectCompare`, `ConditionGameObjectComponentEnabled`, `ConditionGameObjectComponentExists`, `ConditionGameObjectExists`, `ConditionGameObjectLayerMask`, `ConditionGameObjectTag`

**Input:** ~12 conditions covering keyboard, mouse, gamepad, and Input Actions (e.g., `ConditionInputIsKeyPress`, `ConditionInputMousePress`, `ConditionInputIsGamepadPress`, etc.)

**Math:** Arithmetic (`ConditionMathCompareDecimals`, `ConditionMathCompareIntegers`), Boolean (`ConditionMathAlwaysTrue/False`, `ConditionMathCompareBooleans`), Geometry (`ConditionMathCompareDirections`, `ConditionMathCompareDistance`, `ConditionMathComparePoints`, etc.)

**Physics:** `ConditionPhysicsCheckBox2D/3D`, `ConditionPhysicsCheckCapsule`, `ConditionPhysicsCheckCircle`, `ConditionPhysicsCheckSphere`, `ConditionPhysicsCharacter3DFits`, `ConditionPhysicsIsKinematic`, `ConditionPhysicsIsSleeping`, `ConditionPhysicsRaycast2D/3D`

**Platforms:** `ConditionPlatformCheckPlatform`, `ConditionPlatformIsBatch/Console/Editor/Mobile`

**Scenes:** `ConditionScenesIsLoaded`

**Storage:** `ConditionHasSave`, `ConditionHasSaveAtSlot`

**Text:** `ConditionTextContains`, `ConditionTextEquals`

**Transforms:** `ConditionTransformChildCount`, `ConditionTransformIsChild`, `ConditionTransformSiblings`

**Variables:** `ConditionVariablesListEmpty`

**VisualScripting:** `ConditionVisualScriptingConditionsAND`, `ConditionVisualScriptingConditionsOR`

---

## Instruction System (`Instructions/`)

### `Instruction` (abstract)
- **File:** `Instructions/Instruction.cs`
- **Base class** for all instructions. Extends `TPolymorphicItem<Instruction>`.
- **Properties:**
  - `int NextInstruction` — Index of next instruction to execute (default = +1).
- **Methods:**
  - `async Task<InstructionResult> Schedule(Args args, InstructionList parent)` — Schedule execution.
  - `abstract Task<InstructionResult> Run(Args args)` — Execute instruction logic.

### `InstructionList`
- **File:** `Instructions/InstructionList.cs`
- **Serializable list** of `Instruction` objects. Extends `TPolymorphicList<Instruction>`. Runs instructions sequentially with async support, cancellation, and conditional branching.

### `InstructionResult`
- **File:** `Instructions/Helpers/InstructionResult.cs`
- Result type indicating `Default` (continue), `Stop` (halt), or `Jump(int index)`.

### Instruction Base Types (`Instructions/Collection/`)

These abstract base types group shared logic for instruction categories:

**Cameras/Shots:**
`TInstructionShot` (root) · `TInstructionShotAnchor` · `TInstructionShotAnimation` · `TInstructionShotFirstPerson` · `TInstructionShotFollow` · `TInstructionShotHeadBobbing` · `TInstructionShotHeadLeaning` · `TInstructionShotLockOn` · `TInstructionShotLook` · `TInstructionShotNoise` · `TInstructionShotPeek` · `TInstructionShotThirdPerson` · `TInstructionShotTrack` · `TInstructionShotZoom`

**Characters:**
`TInstructionCharacterNavigation` · `TInstructionCharacterProperty`

**Common:**
`TInstructionAnimator` · `TInstructionGameObject` · `TInstructionLight` · `TInstructionArithmetic` · `TInstructionBoolean` · `TInstructionGeometryDirections` · `TInstructionGeometryPoints` · `TInstructionShading` · `TInstructionText` · `TInstructionPhysics2DOverlap` · `TInstructionPhysics3DOverlap` · `TInstructionRenderer` · `TInstructionTransform`

**Variables:**
`TInstructionVariablesCollect`

### Built-in Instructions (`Instructions/Collection/`)

**Cameras:**
- **Camera:** `InstructionCameraShotChange`, `InstructionCameraShotRevertPrevious`, `InstructionCameraSmoothTime`, `InstructionCameraSize`, `InstructionCameraProjection`, `InstructionCameraFOV`, `InstructionCameraCullingMask`, `InstructionShotSetMain`
- **Shakes:** `InstructionCameraShakeBurst`, `InstructionCameraShakeSustain`, `InstructionCameraStopBursts`, `InstructionCameraStopSustain`
- **Shots:** ~36 instructions for all shot types (Anchor, Animation, FirstPerson, Follow, LockOn, Look, ThirdPerson, Zoom, HeadBobbing, HeadLeaning, Noise, Peek, Track)

**Characters:**
- **Animation:** `InstructionCharacterEnterState`, `InstructionCharacterGesture`, `InstructionCharacterSmoothTime`, `InstructionCharacterStateWeight`, `InstructionCharacterStopGesture`, `InstructionCharacterStopState`
- **Busy:** `InstructionCharactersSetAvailable`, `InstructionCharactersSetBusy`
- **Combat:** `InstructionCharacterAddCandidateTarget`, `InstructionCharacterClearTarget`, `InstructionCharacterRemoveCandidateTarget`, `InstructionCharacterSetInvincible`, `InstructionCharacterSetPoise`, `InstructionCharacterSetTarget`, `InstructionCharacterTargetsClosest/Direction/Next/Previous`, `InstructionCycleTargetInList`
- **Footsteps:** `InstructionCharacterChangeFootsteps`, `InstructionCharacterFootstepsActive`, `InstructionCharacterPlayFootstep`, `InstructionCharacterSetFulcrum`
- **IK:** `InstructionCharacterIKFeetActive`, `InstructionCharacterIKLeanActive`, `InstructionCharacterIKLookActive/Clear/Start/Stop`
- **Interaction:** `InstructionCharacterInteract`
- **Navigation:** ~12 instructions (Dash, Driver, Facing, Follow, Jump, MoveDirection, MoveStop, MoveTo, Teleport, SetDashes, CancelDash)
- **Player:** `InstructionCharacterChangePlayer`, `InstructionCharacterPlayer`
- **Properties:** ~17 instructions (Kill, Revive, AngularSpeed, Axonometry, CanJump, Collision, Gravity, Height, IsControllable, JumpForce, Mannequin Position/Rotation/Scale, Mass, MoveSpeed, Radius, TerminalVelocity, TimeMode, ResetVerticalVelocity)
- **Ragdoll:** `InstructionCharacterRecoverRagdoll`, `InstructionCharacterStartRagdoll`
- **Visuals:** `InstructionCharacterAttachProp`, `InstructionCharacterChangeModel`, `InstructionCharacterDropProp`, `InstructionCharacterPutOn/TakeOffSkinMesh`, `InstructionCharacterRemoveProp`

**Common:**
- **Animations:** `InstructionAnimatorBlendShape`, `ChangeFloat/Integer`, `Layer`, `PlayAnimation`, `SetAnimation`, `SetBoolean`, `SetTrigger`
- **Application:** `InstructionAppCursorLock`, `InstructionAppOpenWeb`, `InstructionAppQuit`, `InstructionCursorTexture`, `InstructionCursorVisibility`
- **Audio:** ~22 instructions (Ambient Play/Stop, Music Play/Stop, SFX Play/Stop, Speech Play/Stop, UI Play, Mixer Parameter, Snapshot, Source Pitch/Volume, Volume Master/Music/SFX/Speech/Ambient/UI, SetAudioClip)
- **Debug:** `InstructionCommonDebugBeep/Comment/ConsoleClear/ConsoleToggle/Number/Pause/Text`, `InstructionDebugGizmosLine`, `InstructionsCommonDebugStep`
- **GameObjects:** ~18 instructions (AddComponent, Destroy, Disable/Enable Collider/Component/Renderer, Instantiate, Layer, Name, PoolDestroy, PoolPrewarm, RemoveComponent, SetActive, SetGameObject, Tag, ToggleActive)
- **Input:** `InstructionInputActionAssetDisable/Enable`, `InstructionInputMapAssetDisable/Enable`, `InstructionInputTouchstickVisibilityLeft/Right`
- **Lights:** `InstructionLightChangeColor`, `InstructionLightChangeIntensity`
- **Logic:** `InstructionLogicBroadcastMessage`, `CallMethod`, `CheckConditions`, `HotspotsActive`, `RaiseSignal`, `RestartInstructions`, `RunActions/Conditions/Trigger`, `StopActions/Conditions/Trigger`
- **Math/Arithmetic:** ~13 instructions (Absolute, Add, Clamp, Cosine, Divide, Increment, Modulus, Multiply, Set, Sign, Sine, Subtract, Tangent)
- **Math/Boolean:** ~6 instructions (AND, NAND, NOR, OR, SetBool, Toggle)
- **Math/Geometry:** ~24 instructions (Add Directions/Points, Clamp, Cross/Dot Product, Distance, Normalize, ProjectPlane, ReflectPlane, RemapCoordinates, ScaleProduct, Set Direction/Point/VectorX/Y/Z, Transform/InverseTransform, UniformScale, etc.)
- **Math/Shading:** `InstructionShadingLerpColor/Light/Saturation`, `InstructionShadingSetColor`
- **Math/Text:** `InstructionTextJoin/Replace/SetString/Substring`
- **Physics2D:** 10 instructions (AddForce, ChangeMass/Velocity, Explosion, GravityScale, IsKinematic, OverlapBox/Circle, TraceLine)
- **Physics3D:** 10 instructions (AddForce, ChangeMass/Velocity, Explosion, IsKinematic, OverlapBox/Sphere, SetUseGravity, TraceLine)
- **Renderers:** `InstructionRendererChangeMaterial/Color/Float/Texture`, `InstructionSetSprite`
- **Scenes:** `InstructionCommonSceneLoad`, `InstructionCommonSceneUnload`
- **Storage:** `InstructionCommonDelete/Load/LoadLatest/Reset/SaveGame`
- **Time:** `InstructionCommonTimeFrame`, `InstructionCommonTimeScale`, `InstructionCommonTimeWait`
- **Transforms:** `InstructionTransformChangePosition/Rotation/Scale`, `InstructionTransformClearParent`, `InstructionTransformLookAt`, `InstructionTransformSetParent`

**Testing:** `InstructionTester`

**UI:** ~16 instructions (CanvasGroup Alpha/BlockRaycasts/Interactable, ChangeDropdown/GraphicColor/Image/InputField/RectHeight/Width/Slider/Text/TextSize/Toggle, Focus, Submit, Unfocus)

**Variables:** ~17 instructions (ChangeId, Clear, CollectCharacters/Markers, Filter, Iterator Next/Previous/Random, Loop, Move, Remove, Reverse, Shuffle, SortAlphabetically/SortDistance, Swap)

---

## Sequence System (`Sequence/`)

### `ISequence`
- **File:** `Sequence/Sequence/ISequence.cs`
- **Interface** for timeline sequences.
- **Properties:** `T`, `Time`, `Duration`, `Speed`, `IsRunning`, `IsCancelled`
- **Events:** `EventStart`, `EventBeforeUpdate`, `EventAfterUpdate`, `EventComplete`, `EventCancel`
- **Methods:** `T GetTrack<T>()` — Find track by type.

### `Sequence` (abstract)
- **File:** `Sequence/Sequence/Sequence.cs`
- **Abstract base** implementing `ISequence`. Manages `Track[]` and playback timing.
- **Properties:**
  - `float T` — Normalized time [0..1].
  - `float Time` — Elapsed time since start.
  - `float Duration` — (abstract) total duration.
  - `float Speed` — Playback speed.
- **Methods:**
  - `T GetTrack<T>()` — Get first track of type T.

### `Track`
- **File:** `Sequence/Tracks/Track.cs`
- **Base class** for sequence tracks. Contains `Clip[]`.
- **Properties:** `ITrack Interface` — Type reference.

### `TrackDefault : Track`
- **File:** `Sequence/Tracks/TrackDefault.cs`
- Default track implementation.

### `ITrack`
- **File:** `Sequence/Tracks/ITrack.cs`
- **Interface** for track types.

### `Clip`
- **File:** `Sequence/Clips/Clip.cs`
- **Base class** for sequence clips.

### `ClipDefault : Clip`
- **File:** `Sequence/Clips/ClipDefault.cs`
- Default clip implementation.

### `IClip`
- **File:** `Sequence/Clips/IClip.cs`
- **Interface** for sequence clips.

### Enums
- `TrackType` (`Sequence/Enums/TrackType.cs`)
- `TrackAddType` (`Sequence/Enums/TrackAddType.cs`)
- `TrackRemoveType` (`Sequence/Enums/TrackRemoveType.cs`)

---

## Spots System (`Spots/`)

### `Spot` (abstract)
- **File:** `Spots/Spot.cs`
- **Base class** for hotspot interaction spots. Extends `TPolymorphicItem<Spot>`.

### `SpotList`
- **File:** `Spots/SpotList.cs`
- **Serializable list** of `Spot` objects. Extends `TPolymorphicList<Spot>`.

### Built-in Spots (`Spots/Collection/`)

| Spot | File | Description |
|---|---|---|
| `SpotSound` | `Collection/SpotSound.cs` | Plays a sound when interacting |
| `SpotShowText` | `Collection/SpotShowText.cs` | Shows UI text |
| `SpotChangeText` | `Collection/SpotChangeText.cs` | Changes UI text |
| `SpotLook` | `Collection/SpotLook.cs` | Makes camera look at target |
| `SpotCursor` | `Collection/SpotCursor.cs` | Changes cursor appearance |
| `SpotMaterial` | `Collection/SpotMaterial.cs` | Changes material |
| `SpotObjectsActivateObject` | `Collection/SpotObjectsActivateObject.cs` | Activates/deactivates objects |
| `SpotObjectsInstantiatePrefab` | `Collection/SpotObjectsInstantiatePrefab.cs` | Instantiates prefabs |

---

## Common/Helpers

| Class | File | Description |
|---|---|---|
| `ICancellable` | `Common/ICancellable.cs` | Interface for cancellable operations |
| `CopyRunnerInstructionList` | `Common/CopyRunnerInstructionList.cs` | Runner that copies and executes InstructionList |
| `CopyRunnerConditionList` | `Common/CopyRunnerConditionList.cs` | Runner that copies and executes ConditionList |
| `CommandArgs` | `Events/Helpers/CommandArgs.cs` | Arguments for command-based events |

---

## Properties (`Properties/`)

| Class | File | Description |
|---|---|---|
| `GetGameObjectTrigger` | `Properties/Get/Types/GameObjects/GetGameObjectTrigger.cs` | Get Trigger component from GameObject |
| `GetGameObjectHotspot` | `Properties/Get/Types/GameObjects/GetGameObjectHotspot.cs` | Get Hotspot component |
| `GetGameObjectConditions` | `Properties/Get/Types/GameObjects/GetGameObjectConditions.cs` | Get Conditions component |
| `GetGameObjectActions` | `Properties/Get/Types/GameObjects/GetGameObjectActions.cs` | Get Actions component |
