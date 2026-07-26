# Shots, Reloads & Stances — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  

---

## Table of Contents

1. [Shot Types](#shot-types)
2. [Stances](#stances)
3. [Reloading](#reloading)
4. [Shooting State](#shooting-state)
5. [Jamming](#jamming)
6. [Scope](#scope)

---

## Shot Types

### Shot System Hierarchy

```
IShot
 └── TShot (abstract)
      ├── ShotRaycast
      └── TShotProjectile (abstract)
           ├── ShotKinematic
           ├── ShotRigidbody
           └── ShotTracer
```

All shot types implement `IShot.Run(Args, ShooterWeapon, MaterialSoundsAsset, PropertyGetInstantiate, float chargeRatio, float pullTime) → bool`.

### `Shot` (wrapper)

```csharp
[Serializable] public class Shot
```

| Member | Description |
|---|---|
| `Value` | The `TShot` implementation (default: `ShotRaycast`) |
| `GetTrajectory(...)` | Delegates to `Value` |
| `GetLaser(...)` | Delegates to `Value` |

### `TShot` : `IShot`, `IComparer<RaycastHit>`

Abstract base. Provides:

- `GetLaser(...)` — base implementation: computes muzzle position + optional raycast hit point, with `Laser.Offset` from the sight
- `IComparer<RaycastHit>.Compare()` — sorts hits by distance

### `ShotRaycast`

- **Title:** "Raycast"
- **Description:** Instant raycast hit with optional line tracer visual

| Field | Description |
|---|---|
| `LayerMask` | Physics layers to hit |
| `MaxDistance` | Raycast max range |
| `Pierces` | Number of objects to penetrate |
| `UseLineRenderer` | Whether to show a tracer line |
| `Duration` | Tracer line visible duration |
| `LineMaterial` / `Color` / `Width` | Tracer appearance |
| `TextureMode` / `TextureAlign` | Line texture parameters |

**Hit processing:** Uses `RaycastNonAlloc` → sorts by distance → iterates up to `Pierces + 1` hits → calls `weapon.CanHit()` → `weapon.OnHit()` → `MaterialSounds.Play()` → impact effect pooling.

### `TShotProjectile` : `TShot`

Abstract base for projectile-based shots.

| Field | Description |
|---|---|
| `Prefab` | Projectile prefab (must have `Bullet` component) |
| `Delay` | Delay before projectile starts moving |

**`Run()` flow:**
1. Resolves muzzle data and spread direction from the sight
2. For each projectile in `ProjectilesPerShot`:
   - Creates `ShotData`
   - Checks `weapon.CanShoot()` — returns false if insufficient ammo
   - Pools the projectile prefab
   - Calls `weapon.OnShoot()` (deducts ammo, triggers accuracy/recoil)
   - Calls abstract `OnRun(WeaponData, ShotData)` for type-specific initialization

### `ShotKinematic` : `TShotProjectile`

- **Title:** "Kinematic Projectile"
- **Description:** Manually moves a bullet via kinematic physics simulation

| Field | Description |
|---|---|
| `Force` | Initial velocity magnitude |
| `Gravity` | Downward acceleration (default: physics gravity) |
| `AirResistance` | Linear drag coefficient |
| `WindInfluence` | Wind multiplier (0–1) |
| `AttractionForce` / `AttractionTarget` | Homing attraction |
| `LayerMask` | Collision layers |
| `MaxDistance` | Maximum travel distance |
| `HitMode` | `OnImpact` (hit on collision) or `OnTimeout` (hit at timeout) |
| `Pierces` | Max objects to penetrate |
| `Timeout` | Max lifetime before forced hit/despawn |

**`OnRun()`:** Calls `bullet.SetFromKinematic(...)` with all parameters.

**`GetTrajectory()`:** Uses `Bullet.TracePositions()` to predict the arc. Optionally raycasts along the arc.

### `ShotRigidbody` : `TShotProjectile`

- **Title:** "Rigidbody Projectile"
- **Description:** Instantiates with `Rigidbody`, applies force

| Field | Description |
|---|---|
| `Impulse` | Force mode (`Impulse` / `VelocityChange`) |
| `ImpulseForce` | Initial impulse magnitude |
| `Mass` / `AirResistance` / `WindInfluence` | Physics parameters |
| `Attraction` | Force mode for attraction (`Force` / `Acceleration`) |
| `AttractionForce` / `AttractionTarget` | Homing parameters |
| `MaxDistance` | Max travel distance |
| `HitMode` | `OnImpact` or `OnTimeout` |
| `Timeout` | Max lifetime |

**`OnRun()`:** Calls `bullet.SetFromRigidbody(...)`.

**`GetTrajectory()`:** Predicts arc using `Bullet.TracePositions()` with `Physics.gravity.magnitude`.

### `ShotTracer` : `TShotProjectile`

- **Title:** "Tracer Projectile"
- **Description:** Moves along a Bezier curve from muzzle to target

| Field | Description |
|---|---|
| `Speed` | Travel speed along the curve (0–1 normalized rate) |
| `Target` | Target game object to track |
| `DeviationX` / `DeviationY` | Bezier control point offset (world direction) |
| `LayerMask` | Collision layers for raycast |

**`OnRun()`:** Calls `bullet.SetFromTracer(...)`. Uses Bezier curve with:
- P0 = muzzle position
- P1 = target position
- P2 = deviation (cubic Bezier control point)
- P3 = Vector3.zero

**`GetTrajectory()`:** Samples Bezier points at `maxResolution` steps, optionally raycasts along segments.

---

## Stances

### `ShooterStance` : `TStance`

The core shooter combat stance. ID = `"Shooter".GetHashCode()`.

| Property | Description |
|---|---|
| `Id` | `int` stance ID |
| `Character` | Owner character |
| `Args` | Shared args (Self = character, Target = combat target) |
| `CurrentAccuracy` | `float` (0–1, animated) |
| `Reloading` | `Reloading` subsystem |
| `Shooting` | `Shooting` subsystem |
| `Jamming` | `Jamming` subsystem |

**Key Methods:**

| Method | Description |
|---|---|
| `Get(ShooterWeapon)` | Returns `WeaponData` for a weapon |
| `EnterSight(optionalWeapon, sightId)` | Switches sight, exits previous, enters new |
| `ExitSight(optionalWeapon)` | Returns to default sight |
| `PullTrigger(optionalWeapon)` | Initiates firing; auto-reloads if empty |
| `ReleaseTrigger(optionalWeapon)` | Stops firing (triggers charge release) |
| `CancelTrigger(optionalWeapon)` | Cancels a charged shot |
| `Reload(optionalWeapon)` | Starts the reload sequence |
| `StopReload(optionalWeapon, reason)` | Cancels reload |
| `TryQuickReload(optionalWeapon)` | Attempts quick reload — returns `bool` |
| `Jam(optionalWeapon)` | Forces a jam |
| `FixJam(optionalWeapon)` | Plays fix animation |
| `EjectShell(optionalWeapon)` | Spawns shell casing |
| `AccuracyKick(float)` | Instantly reduces accuracy |

All methods accept an optional `ShooterWeapon` parameter. If null, the first equipped shooter weapon is used.

**`OnEnable`** subscribes to:
- `Character.Combat.Targets.EventChangeTarget`
- `Character.Combat.EventEquip` / `EventUnequip`

**`OnLateUpdate`** iterates all weapon data, calls `OnUpdate()`, tracks max accuracy and recovery.

---

## Reloading

### `Reloading`

```csharp
public class Reloading
```

| Property | Description |
|---|---|
| `IsReloading` | `true` if `WeaponReloading != null` |
| `WeaponReloading` | Current weapon being reloaded |
| `ReloadReloading` | Current reload asset |
| `ReloadSpeed` | Speed multiplier from the reload asset |
| `Ratio` | Normalized progress (0–1) |
| `CanQuickReload` | Whether current time is within the quick-reload window |
| `QuickReloadRange` | `Vector2` (x = start, y = end) of the quick window |
| `TriedQuickReload` | Whether quick reload was attempted and failed |
| `CanPartialReload` | Whether trigger pull can cancel reload early |
| `PreviousMagazine` / `CurrentMagazine` | Magazine objects managed by clips |

**`Reload(ShooterWeapon)` flow:**
1. Validates weapon isn't jammed
2. Picks reload asset via `weapon.GetReload(isFull)`
3. Optionally discards magazine ammo
4. Loops playing reload animations until magazine is full or partial-reload stops
5. Calls `weapon.RunOnEnterReload()` / `RunOnExitReload()` for state layer management

**`Stop(weapon, reason)`:** Delegates to `ReloadReloading.Stop(...)`.

**`TryQuickReload(weapon)`:** If within the quick window, cancels with `QuickReload` reason.

---

## Shooting State

### `Shooting`

```csharp
public class Shooting
```

| Property | Description |
|---|---|
| `IsShootingAnimation` | `true` while the fire gesture animation is playing |

**`OnShoot(float duration)`:** Records the finish time of the fire animation. Used by the rig to blend FK/IK.

---

## Jamming

### `Jamming`

```csharp
public class Jamming
```

| Property | Description |
|---|---|
| `IsFixing` | `true` while the fix animation is playing |
| `EventJam` | `Action<IWeapon>` fired when jam occurs |
| `EventFix` | `Action<IWeapon>` fired when jam is fixed |

**`Fix(ShooterWeapon)`:** Plays the jam fix animation (from `weapon.Jam.GetAnimation()`), then clears `IsJammed`.

**`Jam(ShooterWeapon)`:** Immediately sets `IsJammed = true` and fires `EventJam`.

---

## Scope

### `Scope` (readonly struct)

Describes a weapon scope attach point for FPS-style aiming.

| Property | Description |
|---|---|
| `HasScope` | `bool` — whether scope data is valid |
| `Transform` | The weapon's root transform |
| `LocalPosition` / `LocalRotation` | Scope offset in weapon space |
| `Distance` | Eye-to-scope view distance |
| `WorldPosition` / `WorldRotation` | Computed world-space values |
| `WorldDirection` / `LocalDirection` | Forward direction vectors |

Created by `ShooterWeapon.GetScope(Character)` when the active sight has `ScopeThrough = true`.
