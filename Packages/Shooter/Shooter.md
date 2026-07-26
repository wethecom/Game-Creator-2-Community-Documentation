# GameCreator Shooter Package — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  
**Source Root:** `Packages/Shooter/Runtime/`

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core ScriptableObjects](#core-scriptableobjects)
3. [Component Library](#component-library)
4. [Enums](#enums)
5. [Managers](#managers)
6. [Variables](#variables)
7. [Data Structures](#data-structures)

---

## Architecture Overview

The Shooter package provides a modular weapon system built on the GameCreator 2 framework. The architecture follows a layered design:

```
┌─────────────────────────────────────────────────────────────┐
│                     ShooterWeapon (SO)                       │
│  ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌────────────────┐   │
│  │  Fire    │ │ Magazine │ │ Muzzle  │ │  Projectile    │   │
│  ├──────────┤ ├──────────┤ ├─────────┤ ├────────────────┤   │
│  │  Mode    │ │ Ammo ref │ │ Pos/Rot │ │ Shot (Raycast/  │   │
│  │  FireRate│ │ Size     │ │         │ │  Kinematic/     │   │
│  │  Burst   │ │ AutoReload│ │         │ │  Rigidbody/     │   │
│  │  Charge  │ │          │ │         │ │  Tracer)        │   │
│  └──────────┘ └──────────┘ └─────────┘ └────────────────┘   │
│  ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌────────────────┐   │
│  │ Accuracy │ │  Recoil  │ │  Shell  │ │     Jam        │   │
│  ├──────────┤ ├──────────┤ ├─────────┤ ├────────────────┤   │
│  │ SpreadX/Y│ │ Cam Recoil│ │ Ejection│ │ Chance/Anim    │   │
│  │ Kick     │ │          │ │         │ │                │   │
│  └──────────┘ └──────────┘ └─────────┘ └────────────────┘   │
│  ┌────────────────┐ ┌─────────────────────────────────┐      │
│  │   SightList    │ │          ReloadList              │      │
│  │  SightItem[ ]  │ │          ReloadItem[ ]           │      │
│  └────────────────┘ └─────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     ShooterStance                             │
│  ┌──────────────┐ ┌──────────┐ ┌──────────┐                 │
│  │  WeaponData  │ │Reloading │ │ Shooting │   Jamming        │
│  │  (per weapon)│ │          │ │          │                 │
│  └──────────────┘ └──────────┘ └──────────┘                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     RigShooterHuman (IK Rig)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────┐  │
│  │  HumanFK │ │ HumanIK  │ │ RecoilIK │ │ Biomechanics    │  │
│  │ Pitch/Yaw│ │ Main/Free│ │ Position │ │ (HumanDefault/  │  │
│  │ Lean     │ │ Hand IK  │ │ Rotation │ │  HumanFPS/None) │  │
│  └──────────┘ └──────────┘ └──────────┘ └────────────────┘  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     Aim System                                │
│  IAim ── TAim ──┬── AimCameraDistance                        │
│                  ├── AimCameraRaycast                         │
│                  ├── AimCharacterForward                      │
│                  ├── AimCharacterTarget                       │
│                  ├── AimPointerOnPlane                        │
│                  └── AimPointerOnRaycast                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     Shot System                               │
│  IShot ── TShot ──┬── ShotRaycast                            │
│                    │                                          │
│                    └── TShotProjectile ──┬── ShotKinematic    │
│                                          ├── ShotRigidbody    │
│                                          └── ShotTracer       │
└─────────────────────────────────────────────────────────────┘
```

### Execution Flow

1. **Character equips a `ShooterWeapon`** → `ShooterStance` creates a `WeaponData` and enters the default `Sight`
2. **Trigger Pull** → `ShooterStance.PullTrigger()` → `WeaponData.OnPullTrigger()` → starts per-frame update
3. **Per-frame Update** → `WeaponData.OnUpdate()` evaluates fire mode (Single/Burst/FullAuto/Charge), plays load audio, updates trajectory/laser/crosshair visuals, manages animator parameters
4. **Shot Execution** → `Projectile.Run()` delegates to the configured `TShot` implementation (Raycast, Kinematic, Rigidbody, or Tracer)
5. **Hit Processing** → `ShooterWeapon.OnHit()` applies damage, block/parry logic, hit reactions, force, and runs VS instructions

---

## Core ScriptableObjects

### `ShooterWeapon` : `TWeapon`

The central weapon asset. Exposes all weapon subsystems as serialized fields.

| Property | Type | Description |
|---|---|---|
| `Magazine` | `Magazine` | Ammo container configuration |
| `Muzzle` | `Muzzle` | Barrel position/rotation |
| `Fire` | `Fire` | Fire mode, rate, burst, charge |
| `Projectile` | `Projectile` | Shot type and impact config |
| `Accuracy` | `Accuracy` | Spread, kick, recovery |
| `Recoil` | `Recoil` | Camera recoil on shoot |
| `Shell` | `Shell` | Shell ejection config |
| `Jam` | `Jam` | Jam chance and animation |
| `Sights` | `SightList` | Polymorphic list of `SightItem` |
| `Reloads` | `ReloadList` | Polymorphic list of `ReloadItem` |
| `Animations` | `Animations` | Animation clip references |
| `LastShotData` | `ShotData` (static) | Last shot fired in the session |

Key methods:
- `GetScope(Character)` → returns `Scope` struct if the current sight has `ScopeThrough` enabled
- `GetReload(Character, bool isFull)` → picks the first valid `Reload` asset
- `RunOnEquip(RunOnUnequip` → manages state layers and animator controller

### `Ammo` : `ScriptableObject`

Defines an ammunition type used by `Magazine`.

| Property | Description |
|---|---|
| `Id` | Unique `IdString` identifier |
| `IsInfinite` | If true, never depletes |
| `GetTotalAmmo(Args)` | Returns total available ammo |
| `Remove(int, Args)` | Deducts ammo (no-op if infinite) |

### `Reload` : `ScriptableObject`, `IStageGizmos`

A reload animation asset with embedded timeline sequence.

| Property | Description |
|---|---|
| `Animation` | Primary reload animation clip |
| `Mask` | Avatar mask for the reload animation |
| `ReloadSequence` | `RunReloadSequence` with Magazine/Quick tracks |
| `Duration` | Animation length in seconds |
| `GetDiscardMagazineAmmo(Args)` | Whether remaining ammo is discarded |
| `GetReloadAmount(Args)` | Returns INFINITY if mode is Maximum, else configured value |

Internal methods:
- `Play(Character, speed, cancel, args)` → plays animation + sequence, runs OnStart/OnFinish instructions
- `CanQuickReload(float t)` → checks if time falls within the `ClipReloadQuick` window
- `Stop(Character, cancel, args, CancelReason)` → cancels reload with reason

### `Sight` : `ScriptableObject`

A sight/perspective configuration for aiming.

| Property | Description |
|---|---|
| `Aim` | Aim strategy (`Aim` wrapper) |
| `Biomechanics` | Biomechanics strategy (`Biomechanics` wrapper) |
| `Trajectory` | `SightTrajectory` — trajectory line rendering |
| `Crosshair` | `SightCrosshair` — crosshair visibility and skin |
| `Laser` | `SightLaser` — laser sight rendering |
| `SmoothTime` | FK/IK rotation smoothing |
| `Priority` | When multiple sights are active, highest priority wins |
| `CanShoot(Args)` | Condition check from `m_CanShoot` |
| `{Reloading,Shooting,Fixing}UsesFK/IK` | Controls IK rig blending |

### `Crosshair` : `TSkin<GameObject>`

A skin asset wrapping a crosshair prefab. The `Create()` method instantiates a hidden copy.

---

## Component Library

### `Bullet` : `MonoBehaviour`

Runtime projectile component shared by all projectile-based shot types. Runs at `EXECUTION_ORDER_LAST_LATER`.

**Modes:**

| Mode | Description |
|---|---|
| `UseTracer` | Bezier-curve interpolation from muzzle to target |
| `UseRigidbody` | Physics-driven with `ForceMode`, wind, and attraction |
| `UseKinematic` | Manual kinematic simulation with drag/gravity/wind/attraction |

Key methods:
- `SetFromTracer(...)` / `SetFromRigidbody(...)` / `SetFromKinematic(...)` — initialize bullet mode
- `TracePositions(points, position, force, ...)` — static trajectory prediction used by the trajectory line

### `Laser` : `MonoBehaviour`

Renders a laser sight line from muzzle to hit point using `LineRenderer`. Created dynamically by `Laser.Create(prefabDot)`. Auto-disables each frame; re-enabled by `Set(...)`.

### `Tracer` : `MonoBehaviour`

Renders a shot tracer line that animates from source toward target. Created via pooling in `ShotRaycast`.

### `Trajectory` : `MonoBehaviour`

Renders a projectile trajectory preview arc using `LineRenderer` with a `NativeArray<Vector3>` for performance. Created by `Trajectory.Create(maxLength, prefabDot)`.

### `Well` : `MonoBehaviour`

Animates a magazine or prop from source to target local position/rotation over a duration using `LateUpdate` lerp.

---

## Enums

### `CancelReason`
| Value | Description |
|---|---|
| `None` | No cancellation |
| `ForceStop` | Abrupt stop (e.g., unequip) |
| `QuickReload` | Quick reload triggered during window |
| `PartialReload` | Trigger pulled mid-reload to stop early |

### `ShootMode`
| Value | Description |
|---|---|
| `Single` | One shot per trigger pull |
| `Burst` | Fixed number of shots per pull |
| `FullAuto` | Continuous fire while trigger held |
| `Charge` | Charged shot with min/max charge time |

### `FullAutoLoading`
| Value | Description |
|---|---|
| `Instant` | No load delay |
| `Progressive` | Fire rate increases as load progresses |
| `WaitToLoad` | Must fully load before next shot |

### `HumanHand`
| Value | Description |
|---|---|
| `None` | No free hand |
| `LeftHand` | Use left hand as free hand |
| `RightHand` | Use right hand as free hand |

---

## Managers

### `WindManager` : `Singleton<WindManager>`

Global wind simulation affecting projectile trajectories.

| Property | Description |
|---|---|
| `Wind` | `Vector3` — direction × magnitude (set triggers `EventChange`) |
| `Direction` | Normalized wind direction |
| `Magnitude` | Wind force magnitude |
| `EventChange` | `Action` fired when Wind is set |

Used by `Bullet` kinematic and rigidbody simulations to apply wind force scaled by each shot's `WindInfluence`.

---

## Variables

### `ValueShooterWeapon` : `TValue`

Variable type for local/global variable systems. Type ID: `"shooter-weapon"`. Stores a reference to a `ShooterWeapon` asset.

---

## Data Structures

### `ShotData` (struct)

Container for all data about a single shot. Created per projectile/bullet in a shot.

| Field | Description |
|---|---|
| `Source` | `Character` who fired |
| `Weapon` | `ShooterWeapon` used |
| `SightId` | `IdString` of the sight used |
| `Prop` | Instantiated weapon prop `GameObject` |
| `Projectile` | `GameObject` of the spawned projectile (if any) |
| `ShootPosition` / `ShootDirection` | World-space muzzle point and aim direction |
| `HitPoint` | World-space hit point (set on impact) |
| `Cartridges` | Ammo consumed by this shot |
| `ChargeRatio` | Normalized charge (0–1) |
| `Delay` | Shot delay before projectile spawns |
| `Distance` | Travel distance before impact |
| `Pierces` | Number of objects penetrated |
| `ImpactSound` / `ImpactEffect` | Hit VFX/SFX assets |
| `UpdateHit(target, point, distance, pierces)` | Records hit and updates static `Last*` fields |
| `UpdateProjectile(go)` | Links the spawned projectile |

Static `Last*` fields capture the most recent shot globally: `LastShooterWeapon`, `LastProp`, `LastShooterPosition`, `LastShooterDirection`, `LastHitObject`, `LastHitPosition`, `LastChargeRatio`, `LastDistance`, `LastNumPierces`.

### `WeaponData`

Runtime state per equipped weapon. Created by `ShooterStance.OnEquipWeapon()`.

Key state:
- `WeaponArgs` / `CombatArgs` — pre-built `Args` instances
- `SightId` — currently active sight
- `IsJammed` / `IsPullingTrigger` / `ChargeRatio`
- `LastShotTime` / `LastShotFrame`
- `PreviousMagazine` / `CurrentMagazine` (managed by reload clips)

Key methods:
- `OnUpdate()` — main per-frame logic (fire modes, animator, trajectory, laser, crosshair, load audio)
- `OnPullTrigger()` / `OnReleaseTrigger()` / `OnCancelTrigger()` — trigger lifecycle
- `OnChangeSight(IdString)` — switches sight, manages crosshair instances

### `MuzzleData` (readonly struct)

| Field | Description |
|---|---|
| `Position` | World-space muzzle position |
| `Direction` | World-space muzzle direction (normalized) |

### `CrosshairData` (struct)

| Field | Description |
|---|---|
| `Instance` | `GameObject` of the instantiated crosshair prefab |
| `Elements` | `CrosshairUI[]` components found on the instance |

### `Scope` (readonly struct)

| Field | Description |
|---|---|
| `HasScope` | Whether this scope is valid |
| `Transform` / `LocalPosition` / `LocalRotation` | Scope position in weapon space |
| `Distance` | Eye-to-scope distance |
| `WorldPosition` / `WorldRotation` / `WorldDirection` | Computed world-space transforms |
