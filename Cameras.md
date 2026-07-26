# GameCreator.Runtime.Cameras API Reference

**Namespace:** `GameCreator.Runtime.Cameras`

The Cameras system provides a flexible camera framework with shot types, transitions, viewport management, shake effects, and clip avoidance. The core architecture separates camera **systems** (`TCamera`) from camera **shots** (`ShotCamera` + `IShotType`).

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      TCamera (MonoBehaviour)                 │
│  ┌───────────────────┐  ┌────────────────────────────────┐  │
│  │  CameraTransition  │  │  CameraViewport               │  │
│  │   (manages shots)  │  │   (aspect/rendering)          │  │
│  └───────────────────┘  └────────────────────────────────┘  │
│  ┌───────────────────┐  ┌────────────────────────────────┐  │
│  │  CameraShakeSystem │  │  TCameraClip (avoid clipping) │  │
│  └───────────────────┘  └────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                        │ uses
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    ShotCamera (MonoBehaviour)                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  IShotType (abstract: TShotType)                      │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │  Shot Systems (IShotSystem / TShotSystem)        │ │ │
│  │  │  Viewport | Zoom | Look | Noise | Follow | ...   │ │ │
│  │  └──────────────────────────────────────────────────┘ │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │  ShotFeatureRecoil                               │ │ │
│  │  └──────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## Components (`Components/`)

### `TCamera` (abstract)
- **File:** `Components/TCamera.cs`
- **Abstract base** for camera system MonoBehaviour. Manages transitions, viewport, shaking, and clipping avoidance.
- **Properties:**
  - `CameraViewport Viewport` — Viewport configuration.
  - `CameraTransition Transition` — Shot transition manager.
  - `TimeMode Time` — Time mode for updates.
- **Events:**
  - `event Action<ShotCamera> EventCut` — Fired on immediate shot cut.
  - `event Action<ShotCamera, float, Easing.Type> EventTransition` — Fired on smooth transitions.
  - `event Action EventBeforeUpdate` — Before camera update.
  - `event Action EventAfterUpdate` — After camera update.
- **Methods:**
  - `void AddSustainShake(int layer, float delay, float transition, ShakeEffect shakeEffect)` — Start sustained shake.
  - `void RemoveSustainShake(int layer, float delay, float transition)` — Stop sustained shake.
  - `void AddBurstShake(float delay, float duration, ShakeEffect shakeEffect)` — Trigger burst shake.
  - `void StopBurstShakes(float delay, float transition)` — Stop all burst shakes.
  - `void Sync()` — Immediately sync transition to current shot.

### `MainCamera : TCamera`
- **File:** `Components/MainCamera.cs`
- **Concrete camera system.** Automatically registered as `ShortcutMainCamera`.
- **Behavior:** On `Awake`, calls `ShortcutMainCamera.Change(this)`.

### `ShotCamera`
- **File:** `Components/ShotCamera.cs`
- **Camera shot MonoBehaviour.** Defines a camera position/rotation via its `IShotType`.
- **Enum `Clipping`:** `AvoidClipping`, `ClipThrough`
- **Properties:**
  - `IShotType ShotType` — The active shot type (e.g., Fixed, Follow, ThirdPerson).
  - `bool IsMainShot` — Whether this is the default main shot.
  - `Vector3 Position` → Delegates to `ShotType.Position`.
  - `Quaternion Rotation` → Delegates to `ShotType.Rotation`.
  - `bool HasTarget` / `Vector3 Target` — Current target info.
  - `bool HasObstacle` — Whether an obstacle is detected.
- **Events:**
  - `event Action<TCamera> EventChangeTo` — Fired when camera transitions to this shot.
  - `event Action<TCamera> EventChangeFrom` — Fired when camera transitions away.
- **Methods:**
  - `void OnEnableShot(TCamera cameraSystem)` — Called when shot becomes active.
  - `void OnDisableShot(TCamera cameraSystem)` — Called when shot becomes inactive.

---

## Shot Types (`Shots/`)

### `IShotType`
- **File:** `Shots/Base/IShotType.cs`
- **Interface** for all camera shot types.
- **Properties:**
  - `bool IsActive` — Whether the shot is currently active.
  - `Transform[] Ignore` — Transforms to ignore for clip avoidance.
  - `ShotCamera ShotCamera` — The owning ShotCamera.
  - `IShotSystem[] ShotSystems` — All attached shot systems.
  - `Vector3 Position` / `Quaternion Rotation` — Calculated camera pose.
  - `bool UseSmoothPosition` / `UseSmoothRotation` — Whether to smooth transitions.
  - `bool HasTarget` / `Vector3 Target` — Look-at target.
  - `bool HasObstacle` — Obstacle detection flag.
  - `Args Args` — Arguments for property evaluation.
  - `ShotFeatureRecoil Recoil` — Recoil feature.
- **Methods:**
  - `void Awake(ShotCamera)`, `Start(ShotCamera)`, `Destroy(ShotCamera)` — Lifecycle.
  - `void Update()` — Per-frame update.
  - `void OnEnable(TCamera)`, `OnDisable(TCamera)` — Activation.
  - `IShotSystem GetSystem(int systemID)` — Access shot system by ID.

### `TShotType` (abstract)
- **File:** `Shots/Base/TShotType.cs`
- **Abstract base** implementing `IShotType`. Provides lifecycle hooks, shot system dictionary, and recoil feature.
- **Properties:**
  - `IShotSystem[] ShotSystems` — All registered shot systems (includes `ShotSystemViewport` by default).
  - `ShotFeatureRecoil Recoil` — Recoil simulation.
- **Virtual Methods:**
  - `OnBeforeAwake` / `OnAfterAwake`, `OnBeforeStart` / `OnAfterStart`, etc. — Extensibility hooks.
- **Methods:**
  - `IShotSystem GetSystem(int systemID)` — Lookup system by ID.

### `TShotTypeLook` (abstract)
- **File:** `Shots/Base/TShotTypeLook.cs`
- **Abstract base** for shot types that support a "look" system (e.g., Follow, LockOn, ThirdPerson).
- Includes `ShotSystemLook` by default.

### Concrete Shot Types

| Class | File | Description |
|---|---|---|
| `ShotTypeFixed` | `ShotTypeFixed.cs` | Static camera, no movement |
| `ShotTypeFollow` | `ShotTypeFollow.cs` | Follows a target with offset |
| `ShotTypeThirdPerson` | `ShotTypeThirdPerson.cs` | Orbit around target |
| `ShotTypeFirstPerson` | `ShotTypeFirstPerson.cs` | First-person camera |
| `ShotTypeLockOn` | `ShotTypeLockOn.cs` | Locks on to a target |
| `ShotTypeAnchorPeek` | `ShotTypeAnchorPeek.cs` | Anchored camera with peek |
| `ShotTypeAnimation` | `ShotTypeAnimation.cs` | Driven by animation |
| `ShotTypeTrack` | `ShotTypeTrack.cs` | Follows a path/track |

### `ShotFeatureRecoil`
- **File:** `Shots/Recoil/ShotFeatureRecoil.cs`
- **Recoil effect** for shot types. Adds temporary offset after firing.

---

## Shot Systems (`Systems/Shots/`)

### `IShotSystem`
- **File:** `Systems/Shots/IShotSystem.cs`
- **Interface** for modular shot behaviors that compose into a shot type.
- **Properties:**
  - `int Id` — Unique system identifier.
- **Methods:**
  - `OnAwake(TShotType)`, `OnStart`, `OnDestroy`, `OnUpdate`, `OnEnable`, `OnDisable`
  - `OnDrawGizmos`, `OnDrawGizmosSelected`

### `TShotSystem` (abstract)
- **File:** `Systems/Shots/TShotSystem.cs`
- **Abstract base** for shot systems. Provides default empty implementations.

### Built-in Shot Systems

| System | ID | File | Description |
|---|---|---|---|
| `ShotSystemViewport` | — | `ShotSystemViewport.cs` | Viewport-aware positioning |
| `ShotSystemZoom` | — | `ShotSystemZoom.cs` | Zoom control (distance/FOV) |
| `ShotSystemLook` | — | `ShotSystemLook.cs` | Look-at target |
| `ShotSystemFollow` | — | `ShotSystemFollow.cs` | Follow target movement |
| `ShotSystemThirdPerson` | — | `ShotSystemThirdPerson.cs` | Third-person orbit. Contains nested `Align` class (`AutoAlign`, `Delay`, `SmoothTime`) accessed via `ShotSystemThirdPerson.Alignment` |
| `ShotSystemFirstPerson` | — | `ShotSystemFirstPerson.cs` | First-person head |
| `ShotSystemLockOn` | — | `ShotSystemLockOn.cs` | Lock-on targeting |
| `ShotSystemAnchor` | — | `ShotSystemAnchor.cs` | Anchor point |
| `ShotSystemAnimation` | — | `ShotSystemAnimation.cs` | Animation-driven |
| `ShotSystemTrack` | — | `ShotSystemTrack.cs` | Path tracking |
| `ShotSystemNoise` | — | `ShotSystemNoise.cs` | Camera noise |
| `ShotSystemPeek` | — | `ShotSystemPeek.cs` | Peek around cover |
| `ShotSystemHeadBobbing` | — | `ShotSystemHeadBobbing.cs` | Head bob effect |
| `ShotSystemHeadLeaning` | — | `ShotSystemHeadLeaning.cs` | Head leaning |
| `ThirdPersonAim` | — | `ThirdPersonAim.cs` | Third-person aiming |

---

## Camera Systems (`Systems/Camera/`)

### Transition

#### `CameraTransition`
- **File:** `Systems/Camera/Transition/CameraTransition.cs`
- **Manages smooth transitions between shot cameras.**
- **Properties:**
  - `ShotCamera CurrentShotCamera` — The active shot.
  - `ShotCamera PreviousShotCamera` — The previous shot.
  - `float SmoothTimePosition` / `SmoothTimeRotation` — Smoothing parameters.
  - `Vector3 Position` / `Quaternion Rotation` — Current interpolated pose.
- **Methods:**
  - `void OnAwake(TCamera camera)` — Initialize.
  - `void OnStart(TCamera camera)` — Start.
  - `void NormalUpdate()` — Update in standard update loop.
  - `void FixedUpdate()` — Update in fixed update loop.
  - `void Sync()` — Immediately snap to current shot.
- **Events:**
  - `event Action<ShotCamera> EventCut`
  - `event Action<ShotCamera, float, Easing.Type> EventTransition`

#### `CameraViewport`
- **File:** `Systems/Camera/Transition/CameraViewport.cs`
- **Manages viewport rect and camera rendering.**

### Shake

#### `ICameraShake`
- **File:** `Systems/Camera/Shake/Base/ICameraShake.cs`
- **Interface** for camera shake effects.

#### `ShakeSystem`
- **File:** `Systems/Camera/Shake/Base/ShakeSystem.cs`
- **Base shake system.**

#### `TCameraShake` (abstract)
- **File:** `Systems/Camera/Shake/Base/TCameraShake.cs`
- **Abstract base** for shake implementations.

#### `CameraShakeBurst`
- **File:** `Systems/Camera/Shake/CameraShakeBurst.cs`
- **One-shot burst shake.** Methods:
  - `void AddBurst(float delay, float duration, ShakeEffect effect)`
  - `void RemoveBursts(float delay, float transition)`

#### `CameraShakeSustain`
- **File:** `Systems/Camera/Shake/CameraShakeSustain.cs`
- **Sustained (looping) shake.** Methods:
  - `void AddSustain(int layer, float delay, float transition, ShakeEffect effect)`
  - `void RemoveSustain(int layer, float delay, float transition)`

#### `ShakeEffect`
- **File:** `Systems/Camera/Shake/ShakeEffect.cs`
- **Data class** defining shake parameters (frequency, amplitude, etc.).
- Constants: `COEF_SHAKE_POSITION`, `COEF_SHAKE_ROTATION`

### Clip Avoidance

#### `TCameraClip` (abstract)
- **File:** `Systems/Camera/AvoidClipping/TCameraClip.cs`
- **Abstract base** for clip avoidance algorithms.

#### `CameraClipNone`
- **File:** `Systems/Camera/AvoidClipping/CameraClipNone.cs`
- **No clip avoidance** (pass-through).

#### `CameraClipZoom`
- **File:** `Systems/Camera/AvoidClipping/CameraClipZoom.cs`
- **Zoom-based clip avoidance.** Pulls camera closer when obstacles detected.

---

## Properties (`Properties/Get/Types/`)

| Class | File | Description |
|---|---|---|
| `GetGameObjectCamera` | `GameObject/GetGameObjectCamera.cs` | Get a `TCamera` component |
| `GetGameObjectCameraMain` | `GameObject/GetGameObjectCameraMain.cs` | Get the main `TCamera` |
| `GetGameObjectShot` | `GameObject/GetGameObjectShot.cs` | Get a `ShotCamera` |
| `GetGameObjectShotMain` | `GameObject/GetGameObjectShotMain.cs` | Get the main `ShotCamera` |
| `GetGameObjectShotPrevious` | `GameObject/GetGameObjectShotPrevious.cs` | Get the previous `ShotCamera` |

---

## Usage Summary

1. **Place a `MainCamera`** (or `TCamera` subclass) in the scene — this is the camera system.
2. **Create `ShotCamera`** objects — each defines a camera perspective via its `ShotType`.
3. **Configure the shot type** (e.g., `ShotTypeThirdPerson` with `ShotSystemZoom`, `ShotSystemLook`, `ShotSystemThirdPerson`, etc.).
4. **Transition** between shots via `CameraTransition.CurrentShotCamera` or using VisualScripting instructions.
5. **Add shake** using `TCamera.AddBurstShake()` / `AddSustainShake()`.
6. **Enable clip avoidance** by setting the `TCamera.Clip` field to `CameraClipZoom`.
