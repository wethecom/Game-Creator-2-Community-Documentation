# GameCreator Melee Package — API Reference

```
Namespace:  GameCreator.Runtime.Melee
Assembly:   GameCreator.Runtime.Melee.dll
Source:     Packages/Melee/Runtime/
```

---

## 1. Overview

The Melee package provides a complete melee combat system for Game Creator 2. It is built around a finite-state machine driven by player input and combo trees.

**Core Pipeline:**

```
Input (Charge/Execute)
    ↓
InputControl + Key (buffered)
    ↓
MeleeStance (TStance)
    ↓
Attacks (TStateMachine)
    ├─ AttackNone     → idle, waiting for input
    ├─ AttackCharge   → hold-to-charge state
    ├─ AttackSkill    → active animation (Anticipation → Strike → Recovery)
    └─ AttackReaction → hit/stagger reaction
        ↓
    AttackSkill.OnEnterPhaseStrike()
        ↓
    Striker.OnBegin() → TStrikerShape.Collect() → StrikeOutput[]
        ↓
    Hit processing (shield check, poise damage, reactions)
        ↓
    Trail (visual weapon trail via TrailArc + TrailMesh)
```

**Data-driven architecture:**

```
ScriptableObject Assets:
    MeleeWeapon → references Shield, ComboTree
    Skill       → references AnimationClip, SkillCharge, SkillStrike, SkillTrail, SkillEffects, MeleeSequence
    Shield      → references StateData, ShieldResponseBlock/Parry/Break
    Combos      → wraps ComboTree
    MeleeReaction → extends Reaction
```

---

## 2. Enums

### `MeleePhase`
| Value | Binary | Meaning |
|-------|--------|---------|
| `None` | `0b000001` | No phase active |
| `Reaction` | `0b000010` | Playing a hit/stagger reaction |
| `Charge` | `0b000100` | Holding charge before releasing |
| `Anticipation` | `0b001000` | Attack wind-up |
| `Strike` | `0b010000` | Active hit detection window |
| `Recovery` | `0b100000` | Attack recovery / end lag |

### `MeleePhaseMask`
A `[Flags]` enum with the same values as `MeleePhase`, used for bitmask comparisons in conditions.

### `MeleeKey`
```csharp
public enum MeleeKey { A, B, C, D, E, F, G, H }
```
Eight input slots. Used to differentiate charge/execute inputs for combo matching.

### `MeleeMode`
```csharp
public enum MeleeMode { Tap = 0, Charge = 1 }
```
- **Tap**: Execute on key press.
- **Charge**: Requires holding the key for a duration.

### `MeleeExecute`
```csharp
public enum MeleeExecute { InOrder, AnyTime }
```
- **InOrder**: Can only follow the previous combo node's children.
- **AnyTime**: Can be triggered from any root-level position (reset).

### `MeleeMotion`
```csharp
public enum MeleeMotion { None, RootMotion, MotionWarp }
```
- **None**: No motion influence.
- **RootMotion**: Uses animation root motion (can be toggled off per clip via `TrackMeleeRootMotionPosition/Rotation`).
- **MotionWarp**: Lerps character and target to warped locations during the Skill animation.

### `MeleeDirection`
```csharp
public enum MeleeDirection { None, Left, Right, Forward, Backwards, Upwards, Downwards }
```
Maps to `ReactionDirection` values; used in `SkillStrike` to determine hit push direction.

### `MeleeStrikers`
```csharp
public enum MeleeStrikers { All, None, ById }
```
Filter for which strikers on a weapon are used during a skill's strike phase.

---

## 3. Components

### `Striker` (`Components/Striker.cs`)
MonoBehaviour placed on weapon props or character bones. Responsible for hit detection.

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `int` | Hashed ID from `UniqueID`, used for `ById` striker filtering |
| `Skill` | `Skill` | Set internally at runtime; the skill being used |
| `OnBegin(Character, Skill)` | `void` | Starts shape collection and trail |
| `OnStop()` | `void` | Stops shape collection and trail |
| `OnUpdate(int predictions)` | `List<StrikeOutput>` | Queries the shape for overlapping colliders, subdivided into `predictions` interpolation steps |

**Inspector fields:**
- `m_ID` (UniqueID) — identifier string for `MeleeStrikers.ById` filtering
- `m_LayerMask` — `Physics.Overlap*` layer mask
- `m_Section` (PropertyGetGameObject) — the transform that drives striker position/rotation
- `m_Shape` (TStrikerShape) — capsule or sphere overlap shape
- `m_Trail` (Trail) — visual trail renderer data

### `CanHit` (`Components/CanHit.cs`)
MonoBehaviour on hit-able objects. Override `AllowHits(Character attacker)` to filter which attackers can hit this object.

---

## 4. Cameras

### `ShotTypeSoftLock`
A camera shot type (`TShotTypeLook`) that orbits around a midpoint between the character and its combat target.

| Member | Description |
|--------|-------------|
| `AddRotation(float pitch, float yaw)` | Adds orbital rotation |

Contains two systems:
- `ShotSystemLook` — default look-at system, defaults to `GetDirectionMeleeCharacterTarget` direction
- `ShotSystemSoftLock` — the orbital soft-lock logic

### `ShotSystemSoftLock`
The orbital soft-lock system.

| Inspector Field | Type | Description |
|----------------|------|-------------|
| `m_InputOrbit` | `InputPropertyValueVector2` | Orbit input |
| `m_MinDistance` / `m_MaxDistance` | float | Distance range for lerp |
| `m_Height` / `m_Radius` | float | Default height & radius |
| `m_ExtraHeight` / `m_ExtraRadius` | float | Added when fully locked |
| `m_InputSensitivityX/Y` | PropertyGetDecimal | Orbit sensitivity |
| `m_MaxPitch` | float (1–179) | Vertical angle clamp |
| `m_SmoothTime` | float | Smooth-damp time |

| Method | Description |
|--------|-------------|
| `SetRotation(pitch, yaw)` | Instantly set camera angles |
| `SetDirection(Vector3 direction)` | Set direction to look |

The `Ignore` property returns both the source character and its primary target transforms for camera occlusion.

---

## 5. Variables (Custom Value Types)

### `ValueMeleeWeapon`
- Type ID: `"melee-weapon"`
- Stores `MeleeWeapon`
- Category: `Melee/Melee Weapon`
- Not savable (`CanSave = false`)

### `ValueShield`
- Type ID: `"shield"`
- Stores `Shield`
- Category: `Melee/Shield`
- Not savable

### `ValueSkill`
- Type ID: `"skill"`
- Stores `Skill`
- Category: `Melee/Skill`
- Not savable

---

## 6. UI

### `MeleeWeaponUI`
Monitors a character's equipped melee weapon and updates Unity UI elements.

| Inspector Field | Description |
|----------------|-------------|
| `m_Character` | Character to monitor |
| `m_WeaponName` | Text reference for weapon name |
| `m_WeaponDescription` | Text reference for weapon description |
| `m_WeaponIcon` | Image for weapon sprite |
| `m_WeaponColor` | Image for weapon color |
| `m_ActiveHasWeapon` | GameObject active when weapon equipped |
| `m_ActiveHasNoWeapon` | GameObject active when no weapon |

---

## 7. Utilities

### `AttackSpeed`
```csharp
public readonly struct AttackSpeed(float anticipation, float strike, float recovery)
```
Speed multipliers per phase. Defaults are read from `Skill.m_SpeedAnticipation/Strike/Recovery`.

### `AttackDuration`
```csharp
public readonly struct AttackDuration(float anticipation, float strike, float recovery)
```
Real-time duration of each phase, computed from animation length × phase ratio / speed.
`Total` = anticipation + strike + recovery.

### `AttackRatio`
```csharp
public readonly struct AttackRatio(float anticipation, float strike, float recovery)
```
Normalized [0..1] ratios for each phase (from `ClipMeleePhases`).

### `ComboSelector`
Serializable helper that switches between an asset-based `Combos` reference and an embedded `ComboTree`.
```csharp
public ComboTree Get => /* asset or embedded */
```

### `CancelMeleeSequence`
```csharp
public class CancelMeleeSequence : ICancellable
```
Simple cancellation token. `IsCancelled` is set to `true` when a skill is stopped.

### `RunnerMeleeSequence`
```csharp
public class RunnerMeleeSequence : TRunner<MeleeSequence>
```
Pooled runner that instantiates `MeleeSequence` on a hidden GameObject for execution.

### `RunMeleeSequence`
Serializable wrapper that pools `RunnerMeleeSequence` instances. Used by `Skill` to run the sequence.
```csharp
public T GetTrack<T>() where T : ITrack
public float GetDilated(float t, AttackSpeed speed)
public AttackRatio GetPhasesDilatedRatios(AttackSpeed speeds)
public async Task Run(name, time, speed, duration, animation, token, args)
public static GameObject CreateTemplate(MeleeSequence value)
```

### `ChargeMatch`
```csharp
public readonly struct ChargeMatch(int previousComboId, int chargeId)
```
Returned by `ComboTree.MatchCharge()`; stores the combo node ID to charge from and the previous combo node.

### `ComboItemParent`
```csharp
public readonly struct ComboItemParent(MeleeKey key, MeleeMode mode, MeleeExecute when)
```
Read-only snapshot of a combo item's key/mode/when, used for chain visualization.

### `MeleeMunition`
```csharp
public class MeleeMunition : TMunitionValue
```
Minimal munition value; always returns empty string for `ToString()`.
