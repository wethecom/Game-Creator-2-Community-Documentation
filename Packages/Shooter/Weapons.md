# Weapon System — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  

---

## Table of Contents

1. [Fire](#fire)
2. [Magazine](#magazine)
3. [Muzzle](#muzzle)
4. [Accuracy](#accuracy)
5. [Recoil](#recoil)
6. [Projectile](#projectile)
7. [Jam](#jam)
8. [Shell](#shell)
9. [Animations](#animations)
10. [SightItem / SightList](#sightitem--sightlist)
11. [ReloadItem / ReloadList / ReloadSequence](#reloaditem--reloadlist--reloadsequence)

---

## Weapon Subsystem Diagram

```
ShooterWeapon
├── Magazine ───────── Ammo asset, size, auto-reload, discard
├── Muzzle ─────────── Local position/rotation of barrel
├── Fire ───────────── Mode, rate, burst, charge, audio, effects
├── Projectile ─────── Shot type (Shot.cs) + Impact SFX/VFX
├── Accuracy ───────── Spread X/Y, kick, recover, motion/airborne
├── Recoil ─────────── Camera recoil kick on shoot
├── Shell ──────────── Ejection position/force/torque
├── Jam ────────────── Jam chance, animation, fix animation
├── SightList ──────── Polymorphic list of SightItem
├── ReloadList ─────── Polymorphic list of ReloadItem
└── Animations ─────── Idle, Shoot, Reload, Jam, Charge clips
```

---

## Fire

Configuration for how the weapon fires.

```csharp
[Serializable] public class Fire
```

| Property | Type | Description |
|---|---|---|
| `Mode` | `ShootMode` | Single, Burst, FullAuto, or Charge |
| `AutoLoading` | `FullAutoLoading` | Instant, Progressive, or WaitToLoad |
| `FireAvatarMask` | `AvatarMask` | Mask for fire animation |
| `ForceEnabled` | `bool` | Whether physics force is applied on hit |
| `Force` | `float` | Impulse force magnitude |

**Getter Methods:**

| Method | Returns | Description |
|---|---|---|
| `ProjectilesPerShot(Args)` | `int` | Number of projectiles spawned per shot |
| `CartridgesPerShot(Args)` | `int` | Ammo cartridges consumed per shot |
| `FireRate(Args)` | `float` | Shots per second |
| `Burst(Args)` | `int` | Number of shots in burst mode |
| `MinChargeTime(Args)` | `float` | Minimum charge time before shot |
| `MaxChargeTime(Args)` | `float` | Maximum charge time |
| `AutoRelease(Args)` | `bool` | Whether charged shot auto-fires |
| `ReleaseDuration(Args)` | `float` | Duration before auto-release |
| `AutoLoadDuration(Args)` | `float` | Duration for progressive/wait loading |
| `FireAnimation(Args)` | `AnimationClip` | Gesture animation on shoot |
| `FireConfig(AnimationClip)` | `ConfigGesture` | Gesture config from transition/root-motion settings |
| `FireAudio(Args)` | `AudioClip` | Shot sound effect |
| `EmptyAudio(Args)` | `AudioClip` | "Click" sound when out of ammo |
| `LoadStartAudio(Args)` | `AudioClip` | Charge/load start sound |
| `LoadLoopAudio(Args)` | `AudioClip` | Charge/load loop sound |
| `LoadMinPitch(Args)` / `LoadMaxPitch(Args)` | `float` | Pitch range for load loop |
| `MuzzleEffect(Args)` | `GameObject` | Muzzle flash/spawned effect |
| `Power(Args)` | `double` | Hit reaction power value |
| `BlockedAudio(Args)` | `AudioClip` | Sound when shot is blocked |
| `ParriedAudio(Args)` | `AudioClip` | Sound when shot is parried |

---

## Magazine

Ammunition container configuration.

```csharp
[Serializable] public class Magazine
```

| Method | Returns | Description |
|---|---|---|
| `GetTotalAmmo(Args)` | `int` | Total ammo from the linked `Ammo` asset |
| `GetHasMagazine(Args)` | `bool` | Whether the weapon uses a detachable magazine |
| `GetMagazineSize(Args)` | `int` | Capacity of the magazine |
| `AutoReload(Args)` | `bool` | Auto-reload when empty on trigger pull |
| `EnoughAmmo(ShotData, Args)` | `bool` | Checks ammo availability before shot |
| `DiscardMagazine(int, Args)` | `void` | Removes ammo from pouch (for discard-on-reload) |
| `OnShoot(int, Args)` | `void` | Deducts cartridges from ammo pool |

The `Ammo` field links to an `Ammo` ScriptableObject asset. If null, ammo is unavailable.

---

## Muzzle

Barrel position and rotation in weapon-local space.

```csharp
[Serializable] public class Muzzle
```

| Method | Returns | Description |
|---|---|---|
| `GetPosition(Args)` | `Vector3` | World-space muzzle position (from `args.Target`) |
| `GetRotation(Args)` | `Quaternion` | World-space muzzle rotation |
| `LocalPosition` | `Vector3` | Local-space offset (read-only) |

---

## Accuracy

Controls weapon spread and accuracy recovery.

```csharp
[Serializable] public class Accuracy
```

| Method | Returns | Description |
|---|---|---|
| `GetAccuracyRecover(Args)` | `float` | Speed of accuracy recovery per second |
| `OnShoot(Args)` | `void` | Applies accuracy kick to stance |
| `CalculateTargetAccuracy(ShooterStance, WeaponData)` | `float` | Computes target accuracy considering motion, airborne, and min accuracy |
| `CalculateSpread(Args)` | `Vector2` | Returns random spread (x = horizontal, y = vertical) degrees, modulated by stance accuracy |

**Spread Formula:**
```
raw = Random(-1..1, -1..1).normalized × (MaxSpreadX, MaxSpreadY)
bias = 1 - pow(Random, SpreadBias)
result = raw × bias × CurrentAccuracy
```

---

## Recoil

Camera recoil applied on shoot.

```csharp
[Serializable] public class Recoil
```

| Method | Returns | Description |
|---|---|---|
| `OnShoot(Args)` | `void` | Applies recoil to the camera's current `ShotCamera` via `ShotType.Recoil.Run(duration, recoil)` |

Recoil values:
- `RecoilX` / `RecoilY` — random-range angles (negated for upward kick)
- `RecoilDuration` — time over which the recoil is applied
- `UseRecoil` — condition to enable/disable

---

## Projectile

Bridge between `ShooterWeapon` and the shot system. Selects the concrete `Shot` type and provides impact configuration.

```csharp
[Serializable] public class Projectile
```

| Method | Returns | Description |
|---|---|---|
| `Run(Args, ShooterWeapon, float chargeRatio, float pullTime)` | `bool` | Delegates to `m_Shot.Value.Run(...)` |
| `GetTrajectory(List<Vector3>, int, float, EnablerLayerMask, WeaponData)` | `Vector3` | Returns trajectory points + optional hit normal |
| `GetLaser(out Vector3, out Vector3, float, EnablerLayerMask, WeaponData)` | `Vector3` | Returns laser line endpoints + hit normal |

The `m_Shot` field is a `Shot` wrapper containing a `[SerializeReference] TShot` (default: `ShotRaycast`).

---

## Jam

Weapon jamming configuration.

```csharp
[Serializable] public class Jam
```

| Method | Returns | Description |
|---|---|---|
| `Run(Args, bool isJammed)` | `bool` | Returns true if jam occurs (checks random against chance; always true if already jammed) |
| `GetAnimation(Args)` | `AnimationClip` | Fix-jam animation |
| `GetSpeed(Args)` | `float` | Fix animation speed |
| `GetAudio(Args)` | `AudioClip` | Jam sound effect |
| `Mask` | `AvatarMask` | Avatar mask for fix animation |

---

## Shell

Shell casing ejection configuration.

```csharp
[Serializable] public class Shell
```

| Method | Returns | Description |
|---|---|---|
| `Eject(Args)` | `void` | Instantiates shell prefab, applies force + torque via Rigidbody |
| `Position` | `Vector3` | Local ejection position |
| `Rotation` | `Quaternion` | Local ejection rotation |

The shell is placed on `IgnoreRaycast` layer (layer 2). Force and torque are `VelocityChange` modes.

---

## Animations

References all weapon animation clips for the `AnimatorOverrideController`.

```csharp
[Serializable] public class Animations
```

| Clip | Type | Purpose |
|---|---|---|
| `Idle` | `AnimationClip` | Idle pose |
| `Empty` | `AnimationClip` | Empty magazine pose |
| `Shoot` | `AnimationClip` | Fire gesture |
| `ReloadQuick` | `AnimationClip` | Quick reload (ammo remaining) |
| `ReloadDry` | `AnimationClip` | Dry reload (empty) |
| `JamEnter` | `AnimationClip` | Enter jammed state |
| `JamExit` | `AnimationClip` | Exit jammed state |
| `Jammed` | `AnimationClip` | Jammed idle pose |
| `ChargeProgressMin` | `AnimationClip` | Charge at 0% |
| `ChargeProgressMax` | `AnimationClip` | Charge at 100% |

These are mapped to the `AnimatorOverrideController` in `ShooterWeapon.OnBeforeSerialize()` using fixed animation names (`Weapon@Idle`, `Weapon@Shoot`, etc.).

---

## SightItem / SightList

### `SightItem` : `TPolymorphicItem<SightItem>`

An entry in the weapon's sight list. Maps an `IdString` to a `Sight` asset.

| Property | Description |
|---|---|
| `Id` | `IdString` identifier for this sight |
| `Sight` | The `Sight` ScriptableObject asset |
| `ScopeThrough` | Whether this sight uses scope alignment (FPS-style) |
| `ScopePosition` / `ScopeRotation` | Local scope transform on weapon |
| `ScopeDistance` | Eye-to-scope distance |
| `CanShoot(Args)` | Delegates to `Sight.CanShoot(args)` |
| `Enter(Character, ShooterWeapon)` / `Exit(...)` | Lifecycle |

### `SightList` : `TPolymorphicList<SightItem>`

Collection of `SightItem` entries.

| Property | Description |
|---|---|
| `Length` | Number of sights |
| `DefaultId` | `IdString` of the first sight |
| `Contains(IdString)` | Checks if a sight exists |
| `Get(IdString)` | Returns `SightItem` by ID |

Uses a `Dictionary<IdString, SightItem>` at runtime (built lazily) for O(1) lookups.

---

## ReloadItem / ReloadList / ReloadSequence

### `ReloadItem` : `TPolymorphicItem<ReloadItem>`

An entry in the weapon's reload list.

| Property | Description |
|---|---|
| `Asset` | The `Reload` ScriptableObject asset |
| `SkipWhenFull` | Skip this reload if magazine is full |
| `Check(Character, bool isFull)` | Evaluates conditions |

### `ReloadList` : `TPolymorphicList<ReloadItem>`

Collection with an optional state layer.

| Method | Description |
|---|---|
| `EnterState(Character, speed, Args)` | Crossfades the reload state animation |
| `ExitState(Character, speed, CancelReloadSequence, Args)` | Stops the state animation |
| `Pick(Character, bool isFull)` | Returns the first valid `Reload` asset |

### `ReloadSequence` : `Sequence`

Timeline sequence with three tracks:
- **Track 0 — `TrackReloadMagazine`**: Manages magazine prefab attachment/detachment via `ClipReloadMagazine`
- **Track 1 — `TrackReloadQuick`**: Defines the quick-reload window via `ClipReloadQuick`
- **Track 2 — `TrackDefault`**: Standard instructions track

### `ClipReloadMagazine` : `Clip`

Controls magazine object lifecycle during a reload animation.

| Flow | Action |
|---|---|
| `OnReset` | Instantiates magazine prefab on the `StartOn` bone handle |
| `OnStart` | Activates magazine visibility |
| `OnComplete` | Transfers magazine to `CompleteOn` target with `Well` animation |
| `OnCancel` | Runs both start and finish to avoid dangling objects |

### `ClipReloadQuick` : `Clip`

Defines a time window within the reload animation where a quick-reload can be performed. No custom logic — just the time range from parent `Clip`.

### `TrackReloadMagazine` : `Track`

Handles the magazine clip with yellow color theme. Track type: `Range`. Allows only one clip.

### `TrackReloadQuick` : `Track`

Handles the quick-reload clip with green color theme. Thin borders on left/right connections.

### `CancelReloadSequence` : `ICancellable`

Tracks reload cancellation reason.

| Property | Description |
|---|---|
| `CancelReason` | `CancelReason` enum |
| `IsCancelled` | True if `ForceStop` or `QuickReload` |

### `RunReloadSequence` : `TRun<ReloadSequence>`

Runner that executes a `ReloadSequence` on a pooled `RunnerReloadSequence` instance.

| Method | Description |
|---|---|
| `Run(name, time, speed, animation, token, args)` | Runs the sequence with the given animation |
| `GetTrack<T>()` | Returns a track by type |
| `CreateTemplate(ReloadSequence)` | Creates a template GameObject for pooling |

### `RunnerReloadSequence` : `TRunner<ReloadSequence>`

Pooled runner component that hosts the running `ReloadSequence` instance.
