# Aim + Biomechanics + Rigs — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  

---

## Table of Contents

1. [Aim System](#aim-system)
2. [Biomechanics System](#biomechanics-system)
3. [Rig System (RigShooterHuman)](#rig-system)
4. [Human FK / IK](#human-fk--ik)
5. [Recoil IK](#recoil-ik)
6. [Human Free Hand](#human-free-hand)

---

## Architecture Diagram

```
Sight
├── Aim ─────────────────────────────────────────────┐
│   ├── AimCameraDistance                             │
│   ├── AimCameraRaycast                              │
│   ├── AimCharacterForward                           │
│   ├── AimCharacterTarget                            │
│   ├── AimPointerOnPlane                             │
│   └── AimPointerOnRaycast                           │
│                                                     │
├── Biomechanics ─────────────────────────────────────┤
│   ├── BiomechanicsNone                              │
│   ├── BiomechanicsHumanDefault (FK)                 │
│   │   ├── HumanRotationPitch (spine→head ratios)    │
│   │   ├── HumanRotationYaw   (spine→head ratios)    │
│   │   └── HumanRotationLean  (spine→upper chest)    │
│   ├── BiomechanicsHumanFPS (IK + Scope)             │
│   │   └── HumanRotationLean                         │
│   │                                                 │
│   └── Shared per biomechanics:                      │
│       ├── HumanRecoil (position/rotation/kickback)  │
│       └── HumanFreeHand (secondary hand IK)         │
└─────────────────────────────────────────────────────┘

RigShooterHuman (TRigShooter)
├── FK System: HumanFK × 3 (Pitch, Yaw, Lean)
├── IK System: HumanIK × 6 (Main L/R, Free L/R, Recoil L/R)
└── RecoilIK: Spring-based position/rotation offsets
```

---

## Aim System

### `IAim`

```csharp
public interface IAim
{
    Vector3 GetPoint(Args args);
    void Enter(Character character);
    void Exit(Character character);
}
```

### `TAim` : `TPolymorphicItem<TAim>`, `IAim`

Abstract base with `[Title("Aim")]`. All aim implementations derive from this.

### `Aim` (wrapper)

```csharp
[Serializable] public class Aim
```

| Member | Description |
|---|---|
| `Value` | The `TAim` implementation (default: `AimCameraDistance`) |
| `GetMinAccuracy(Args)` | Minimum accuracy enforced by this aim mode |
| `GetPoint(Args)` | Delegates to `Value.GetPoint(args)` |
| `Enter(Character)` / `Exit(Character)` | Lifecycle |

### Aim Implementations

#### `AimCameraDistance`
- **Title:** "Camera Center at Distance"
- **Category:** Camera Center at Distance
- **Behavior:** Projects a point at a fixed distance from the camera center
- **Fields:** Camera reference, zero distance (default 10m)

#### `AimCameraRaycast`
- **Title:** "Camera Center with Raycast"
- **Category:** Camera Center with Raycast
- **Behavior:** Casts a ray from camera center through the world, projects the character position onto the ray, and returns the first physics hit
- **Fields:** Camera reference, LayerMask
- **Fallback:** 999m forward from camera if no hit

#### `AimCharacterForward`
- **Title:** "Character Forward"
- **Category:** Character Forward
- **Behavior:** Returns a point 999m in front of the character
- **Fields:** Character reference

#### `AimCharacterTarget`
- **Title:** "Character Target"
- **Category:** Character Target
- **Behavior:** Returns the position of the character's combat target, or 999m forward if no target
- **Fields:** Character reference

#### `AimPointerOnPlane`
- **Title:** "Pointer on Plane"
- **Category:** Pointer on Plane
- **Behavior:** Projects cursor position onto a configurable plane (XZ/XY/YZ) relative to a target transform
- **Fields:** Camera, cursor input, target, min distance, plane axis
- **Lifecycle:** Registers cursor input on Enter, disposes on Exit

#### `AimPointerOnRaycast`
- **Title:** "Pointer on Raycast"
- **Category:** Pointer on Raycast
- **Behavior:** Casts a ray from camera through cursor position, returns first non-self hit
- **Fields:** Camera, cursor input, target, min distance, LayerMask
- **Lifecycle:** Registers cursor input on Enter, disposes on Exit
- **Fallback:** 999m forward from target if no hit

---

## Biomechanics System

### `IBiomechanics`

```csharp
public interface IBiomechanics
{
    bool UseKinematics { get; }
    void Enter(Character character, ShooterWeapon weapon, float enterDuration);
    void Exit(Character character, ShooterWeapon weapon, float exitDuration);
}
```

### `TBiomechanics` : `TPolymorphicItem<TBiomechanics>`, `IBiomechanics`

Abstract base. Key abstract properties:

| Property | Type | Description |
|---|---|---|
| `UseKinematics` | `bool` | Whether FK/IK kinematics are enabled |
| `HumanBonesPitch` | `THumanRotations` | Pitch rotation bone weight distribution |
| `HumanBonesYaw` | `THumanRotations` | Yaw rotation bone weight distribution |
| `HumanBonesLean` | `THumanRotations` | Lean rotation bone weight distribution |
| `HumanRecoil` | `HumanRecoil` | Recoil position/rotation/kickback config |
| `HumanFreeHand` | `HumanFreeHand` | Secondary hand IK config |

Concrete methods:
- `GetOpticsPoint(Args)` → returns scope/optics position from `m_Optics` property
- `GetMaxPitch(Args)` / `GetMaxYaw(Args)` → rotation limits

### `TBiomechanicsHuman` : `TBiomechanics`

Provides `HumanRecoil` and `HumanFreeHand` instances.

### Implementations

#### `BiomechanicsNone`
- **UseKinematics:** `false`
- **Description:** No post-processing. All rotation and recoil properties return null/zero.
- **Enter/Exit:** No-op.

#### `BiomechanicsHumanDefault`
- **UseKinematics:** `true`
- **Pitch bones:** `HumanRotationPitch` (spine 0.1, lower chest 0.1, upper chest 0.1, shoulders 0.4, neck 0.2, head 0.2)
- **Yaw bones:** `HumanRotationYaw` (spine 0.25, lower chest 0.25, upper chest 0.25, shoulders 0.1, neck 0.1, head 0.15)
- **Lean bones:** `HumanRotationLean` (spine 20, lower chest 20, upper chest 0)
- **Enter:** Calls `character.IK.RequireRig<RigShooterHuman>()?.OnEnter(weapon, this, enterDuration)`
- **Exit:** Calls `character.IK.GetRig<RigShooterHuman>()?.OnExit(weapon, this, exitDuration)`

#### `BiomechanicsHumanFPS`
- **UseKinematics:** `true`
- **Pitch/Yaw bones:** `null` (uses IK scope alignment instead)
- **Lean bones:** `HumanRotationLean` (same defaults as HumanDefault)
- **Additional fields:** Sway weight, Sway amount, PullOnObstruction (enabler layer mask), MinDistance
- **Enter/Exit:** Same as HumanDefault

---

## Rig System

### `TRigShooter` : `TRigAnimatorIK`

Abstract base for shooter IK rigs. Inherits from the Character IK system.

### `RigShooterHuman` : `TRigShooter`

The main shooter rig with FK and IK subsystems. Has two update passes:
- **Before Camera (`ORDER_BEFORE_CAMERA`):** Sight selection, FK lean update
- **After Camera (`ORDER_AFTER_CAMERA`):** FK pitch/yaw, IK main hand, recoil, free hand

| Property | Description |
|---|---|
| `RIG_NAME` | `"RigShooterHuman"` |
| `RequiresHuman` | `true` |
| `DisableOnBusy` | `true` |
| `LeanAmount` / `LeanDecay` | External lean control (set by VS instructions) |

**Internal State (per frame):**

1. **Sight Selection:** Iterates all equipped `ShooterWeapon` instances, picks the `Sight` with highest `Priority`
2. **FK Target:** Computes pitch/yaw angles from muzzle direction to aim point, clamped by `MaxPitch/MaxYaw`
3. **FK Rotation:** Applies rotation to spine/chest/shoulders/neck/head via `HumanFK` spring-smoothed bone chains
4. **Main Hand IK:** Two-bone IK solver positions the main hand
   - *No scope:* Direct muzzle-to-aim alignment
   - *Scope mode:* Optics-based alignment with optional obstruction pull and sway
5. **Recoil IK:** Applies spring-based recoil position/rotation to the main hand arm chain
6. **Free Hand IK:** Positions the secondary hand via `HumanFreeHand` config with optional pole target

For FK and IK blending, `GetTargetFK()` and `GetTargetIK()` consider:
- Whether the rig is active
- Whether a sight is configured
- Whether reloading/shooting/jamming is occurring (with `UsesFK/UsesIK` sight flags)
- The biomechanics `UseKinematics` flag

---

## Human FK / IK

### `HumanFK` (internal)

Smoothed bone rotation distribution. Maintains `SpringFloat` values for each bone ratio.

| Method | Description |
|---|---|
| `Update(THumanRotations, Args, float decay, float deltaTime)` | Updates target ratios from the rotation config |
| `RotateBody(Animator, Action<Transform, float> operation, float ratio, bool sideR, bool sideL)` | Applies rotation to spine, chest (lower/upper), shoulders, neck, head |

**Bone chain:** Spine → LowerChest → UpperChest → Shoulders (R/L) → Neck → Head

### `HumanIK` (internal)

Two-bone IK solver wrapper for a single arm (upper arm → lower arm → hand).

| Member | Description |
|---|---|
| `Update(Sight, TwoBoneData, float deltaTime, float ratio)` | Smoothly interpolates arm from stored local pose to target pose |

Stores a persistent `m_LastLocal{Pose}` to blend from the current animation pose when IK activates. When the sight changes, `m_UseIK` resets to 0 for smooth transition.

---

## Recoil IK

### `RecoilIK`

Spring-based recoil system for the main hand.

```csharp
public class RecoilIK
```

| Property | Description |
|---|---|
| `Value` | `float` — current impact amplitude (0–1) |
| `Position` | `Vector3` — position offset scaled by impact |
| `Rotation` | `Vector3` — rotation offset scaled by impact |

| Method | Description |
|---|---|
| `OnShoot(Vector2 position, Vector3 rotation, float kickback, float impactDecay, float recoverDecay)` | Sets target offsets and initiates impact/recover cycle |
| `Update(float deltaTime)` | Advances springs |

**Cycle:** On shoot → `m_Recover` snaps to 1 → `m_Impact` lerps to 1 via `m_ImpactDecay` → `m_Recover` decays to 0 → `m_Impact` follows to 0.

---

## Human Free Hand

### `HumanFreeHand`

Controls the secondary (non-dominant) hand placement.

| Property | Description |
|---|---|
| `UseFreeHand` | `bool` — whether a free hand is configured |
| `GetBone(Animator)` | Returns the `Transform` for the configured hand (Left/Right/None) |
| `GetHandle(Args, out pos, out rot, out target)` | Returns IK target position, rotation, and attachment transform |
| `GetPole(Args)` | Optional pole target for elbow direction control |

**Attachment modes:**
- `ToWeapon` — target is the weapon prop (`args.Target`)
- `ToTransform` — target is a custom `PropertyGetGameObject`

---

## Rotation Distributions

### `THumanRotations` (abstract)

Distribution weights across the upper body for a rotation axis.

| Method | Description |
|---|---|
| `GetRatioSpine(Args)` | Spine rotation weight |
| `GetRatioLowerChest(Args)` | Lower chest rotation weight |
| `GetRatioUpperChest(Args)` | Upper chest rotation weight |
| `GetRatioShoulders(Args)` | Shoulder rotation weight |
| `GetRatioNeck(Args)` | Neck rotation weight |
| `GetRatioHead(Args)` | Head rotation weight |

**Concrete implementations:**

| Class | Default Ratios |
|---|---|
| `HumanRotationPitch` | Spine: 0.1, LowerChest: 0.1, UpperChest: 0.1, Shoulders: 0.4, Neck: 0.2, Head: 0.2 |
| `HumanRotationYaw` | Spine: 0.25, LowerChest: 0.25, UpperChest: 0.25, Shoulders: 0.1, Neck: 0.1, Head: 0.15 |
| `HumanRotationLean` | Spine: 20, LowerChest: 20, UpperChest: 0, Shoulders: 0, Neck: 0, Head: 0 |
