# Combat System

```
Namespace:  GameCreator.Runtime.Melee
```

---

## 1. Stance (`MeleeStance`)

The primary entry point for all melee combat logic. Registered as a `TStance` on the Character's combat system.

```
Character.Combat.RequestStance<MeleeStance>()
```

| Member | Description |
|--------|-------------|
| `Id` | Static hash `"Melee".GetHashCode()` |
| `CurrentPhase` | Returns the current `MeleePhase` from the underlying `Attacks` state machine |
| `LastCancelSuccessful` | Whether the last `TryToCancel()` call succeeded |
| `BufferWindow` | Get/set the input buffer window duration (default 0.5s) |
| `EventInputCharge` | Fired when a charge input is queued |
| `EventInputExecute` | Fired when an execute input is queued |
| `InputCharge(MeleeKey key)` | Queue a charge input |
| `InputExecute(MeleeKey key)` | Queue an execute input |
| `PlayReaction(from, input, reaction, canFallback)` | Transition to `AttackReaction` state |
| `PlaySkill(weapon, skill, target)` | Transition to `AttackSkill` state with a specific skill |
| `ForceCancel()` | Immediately cancel any state and return to `AttackNone` |
| `TryToCancel()` | Attempt cancel; only succeeds if the current phase allows it |
| `ResetHitsBuffer()` | Clears the hit buffer on the current `AttackSkill` |
| `Hit(attacker, input, skill)` | Called when this character is hit; checks poise and plays reaction |

---

## 2. Attacks (`Attacks` State Machine)

`Attacks` extends `TStateMachine` with four concrete states:

```
                    ┌────────────────┐
                    │   AttackNone   │  (idle)
                    └───────┬────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
     ┌────────────┐ ┌───────────┐ ┌──────────────┐
     │AttackCharge│ │AttackSkill│ │AttackReaction│
     └────────────┘ └───────────┘ └──────────────┘
```

### `AttackNone`
| Member | Description |
|--------|-------------|
| `Phase` | `MeleePhase.None` |
| Behavior | Polls input; transitions to `AttackCharge` or `AttackSkill` |

### `AttackCharge`
| Member | Description |
|--------|-------------|
| `Phase` | `MeleePhase.Charge` |
| Behavior | Plays the charge state animation, waits for auto-release or execute input |
| Auto-release | If `ComboItem.AutoRelease` is true, automatically fires execute after `timeout` seconds |
| Exit | Transitions to `AttackSkill` on execute input, or returns to `AttackNone` if no valid combo match |

### `AttackSkill`
| Member | Description |
|--------|-------------|
| `Phase` | Dynamic: `Anticipation` / `Strike` / `Recovery` / `None` |
| Events | `EventAnticipation`, `EventStrike`, `EventRecovery` |
| Behavior | Plays the skill animation, manages strikers during strike phase, processes hits, handles motion |
| `TryToCancel()` | Checks `Skill.CanCancel(ratio, speed)` before transitioning to None |
| `ForceCancel()` | Immediately transitions to None |
| `ClearHits()` | Clears the internal `m_HitsBuffer` |

**Phase transitions:**
```
WhenEnter → Anticipation (speed = Anticipation)
    → duration elapsed → OnEnterPhaseStrike()
        → speed = Strike
        → strikers enabled
        → OnUpdatePhaseStrike() called per frame
    → duration elapsed → OnEnterPhaseRecovery()
        → speed = Recovery
        → strikers disabled
        → input polling for next combo
    → duration elapsed → OnEnterPhaseFinish() → Attacks.ToNone()
```

**Motion modes** (per phase update):
- `MeleeMotion.None`: No motion intervention.
- `MeleeMotion.RootMotion`: Toggles `CanUseRootMotionPosition` / `CanUseRootMotionRotation` based on `TrackMeleeRootMotion` clips.
- `MeleeMotion.MotionWarp`: Lerps character and target positions/rotations using `ClipMeleeMotionWarping` parameters with easing.

### `AttackReaction`
| Member | Description |
|--------|-------------|
| `Phase` | `MeleePhase.Reaction` |
| Behavior | Plays a hit/stagger reaction animation. If `ReactionFallback` is true, falls back to the character's `GetHitReaction()`. After `m_CancelTime` the reaction can be cancelled. |

---

## 3. Input System

The input layer buffers charge and execute commands with a time window.

### `Input` (`Classes/Stance/Input/Input.cs`)
| Member | Description |
|--------|-------------|
| `BufferWindow` | Time in seconds that an input remains valid (default 0.5s) |
| `HasChargeInQueue` / `HasExecuteInQueue` | Whether buffered input exists |
| `ChargeKey` / `ExecuteKey` | The key value of the last buffered input |
| `ChargeActiveFrame` / `ExecuteActiveFrame` | The frame when the input was consumed |
| `TimeBetweenExecutions` | Time delta between the last two execute inputs |
| `EventInputCharge` / `EventInputExecute` | Fired on input queue |
| `EventUseCharge` / `EventUseExecute` | Fired on input consume |
| `InputCharge(key)` | Queue charge input |
| `InputExecute(key)` | Queue execute input |
| `ConsumeCharge()` | Returns true and fires `EventUseCharge` if charge queued |
| `ConsumeExecute(out chargeDuration)` | Returns true and computes charge duration |

### `InputControl` (`Classes/Stance/Input/InputControl.cs`)
Internal per-channel (charge/execute) input controller. Uses two `Key` objects — one for the buffered input, one for the consumed key. Implements the buffer window check:
```csharp
HasInQueue => currentTime - m_InputTime <= m_Input.BufferWindow
```

### `Key` (`Classes/Stance/Input/Key.cs`)
Simple wrapper: `HasKey` (bool) and `Value` (MeleeKey).

---

## 4. Combos & Combo Tree

### `ComboTree` (`Classes/Combos/ComboTree.cs`)
Extends `TSerializableTree<ComboItem>`. A tree structure where each node is a `ComboItem`.

| Method | Description |
|--------|-------------|
| `IsRoot(nodeId)` | Returns true if nodeId is a root |
| `GetParentData(comboId)` | Returns `ComboItemParent[]` chain from root to comboId |
| `MatchCharge(previousComboId, input, args)` | Finds a child or root combo whose key matches input and `Mode == Charge`. Checks `InOrder`/`AnyTime` rules. Returns `ChargeMatch`. |
| `MatchExecuteCharge(currentComboId, input, chargeDuration, args)` | After charging, checks if the current combo accepts the execute input with the given charge duration |
| `MatchExecuteTap(previousComboId, input, args)` | Finds a child or root combo whose key matches input and `Mode == Tap` |

### `ComboItem` (`Classes/Combos/ComboItem.cs`)
| Field | Type | Description |
|-------|------|-------------|
| `m_IsDisabled` | bool | If true, this node is skipped |
| `m_Key` | MeleeKey | Required input key |
| `m_Mode` | MeleeMode | Tap or Charge |
| `m_When` | MeleeExecute | InOrder or AnyTime |
| `m_AutoRelease` | bool | Auto-release after timeout |
| `m_Timeout` | PropertyGetDecimal | Charge timeout in seconds |
| `m_HasDelay` | EnablerFloat | Minimum time between consecutive inputs |
| `m_Conditions` | RunConditionsList | Additional conditions to evaluate |
| `m_Skill` | Skill | The skill to play |

Check methods:
- `CheckConsumeExecuteCharge(input, chargeDuration, args)` — validates key, mode, timeout, delay
- `CheckConsumeExecuteTap(input, args)` — validates key, mode (not Charge), delay
- `CheckConsumeCharge(input, args)` — validates key, mode (Charge), active frame, delay
- `CheckConditions(args)` — runs `m_Conditions`

### `Combos` (`ScriptableObjects/Combos.cs`)
Simple ScriptableObject wrapper around a `ComboTree`.

### `ComboSelector`
Switches between an asset `Combos` reference or an embedded `ComboTree` (for per-weapon combos).

---

## 5. Shield System

### `Shield` (`ScriptableObjects/Shield.cs`)
Implements `IShield`. A ScriptableObject defining shield properties.

| Field | Type | Description |
|-------|------|-------------|
| `m_Priority` | int | Shield evaluation order |
| `m_Angle` | PropertyGetDecimal | Blocking angle in degrees |
| `m_ParryTime` | PropertyGetDecimal | Parry window in seconds |
| `m_Defense` | PropertyGetDecimal | Maximum defense points |
| `m_Cooldown` | PropertyGetDecimal | Cooldown after break |
| `m_Recovery` | PropertyGetDecimal | Recovery time |
| `m_State` | StateData | Animation state to play |
| `m_Layer` | int | Animation layer (default 7) |
| `m_Speed` | PropertyGetDecimal | Animation speed |
| `m_TransitionIn` / `m_TransitionOut` | float | State transition duration |
| `m_Block` / `m_Parry` / `m_Break` | ShieldResponse* | Response handlers |

| Method | Description |
|--------|-------------|
| `GetDefense(args)` | Returns defense value |
| `GetCooldown(args)` | Returns cooldown value |
| `GetRecovery(args)` | Returns recovery value |
| `GetAngle(args)` | Returns block angle |
| `CanDefend(character, args, input)` | Returns `ShieldOutput` — checks blocking status, angle, parry window, defense |
| `OnDefend(args, output, reaction)` | Dispatches to the appropriate response handler |
| `OnRaise(character)` | Plays the raise animation state |
| `OnLower(character)` | Stops the raise animation state |

### `ShieldOutput`
Returned by `CanDefend()`:
- `NO_BLOCK` — static, `BlockType.None`
- `true` with `BlockType.Parry` — if within parry window
- `true` with `BlockType.Block` — if defense > 0
- `false` with `BlockType.Break` — if defense depleted

### `TShieldResponse` (base class)
| Field | Type | Description |
|-------|------|-------------|
| `m_Reaction` | Reaction | Reaction animation to play |
| `m_Effect` | PropertyGetGameObject | Visual effect prefab |
| `m_InstructionsList` | RunInstructionsList | VS instructions to execute |
| `Run(args, output, reaction)` | Executes reaction, spawns effect, runs instructions |

Concrete subclasses:
- `ShieldResponseBlock` — fired on `BlockType.Block`
- `ShieldResponseParry` — fired on `BlockType.Parry`
- `ShieldResponseBreak` — fired on `BlockType.Break`

---

## 6. Skills (`ScriptableObjects/Skill.cs`)

A Skill is the core attack data asset. Contains all animation, motion, and hit data for a single attack.

| Field | Type | Description |
|-------|------|-------------|
| `m_Title` / `m_Description` | PropertyGetString | Display name & description |
| `m_Icon` / `m_Color` | PropertyGetSprite / PropertyGetColor | UI visuals |
| `m_Charge` | SkillCharge | Charge state data (StateData + layer) |
| `m_Strike` | SkillStrike | Strike phase configuration |
| `m_Trail` | SkillTrail | Trail overrides |
| `m_Effects` | SkillEffects | Audio, hit pause, hit effects |
| `m_Animation` | AnimationClip | The animation to play |
| `m_Mask` | AvatarMask | Upper/lower body mask |
| `m_Motion` | MeleeMotion | Motion mode (None/RootMotion/MotionWarp) |
| `m_SyncReaction` | Reaction | Synchronized reaction played on the target |
| `m_Gravity` | float [0..1] | Gravity multiplier during skill |
| `m_TransitionIn` / `m_TransitionOut` | float | Animation crossfade time |
| `m_MeleeSequence` | RunMeleeSequence | The sequence timeline |
| `m_SpeedAnticipation/Strike/Recovery` | PropertyGetDecimal | Speed per phase |
| `m_CanBlock` / `m_CanParry` | RunConditionsList | Conditions for defender to block/parry |
| `m_PoiseArmor` / `m_PoiseDamage` | PropertyGetDecimal | Poise values |
| `m_Power` | PropertyGetDecimal | Attack power |
| `m_OnStart` / `m_OnFinish` | RunInstructionsList | VS instructions |
| `m_CanHit` | RunConditionsList | Hit filter conditions |
| `m_OnHit` | RunInstructionsList | Hit-connection instructions |

**Static fields:**
```csharp
public static Vector3 LastHitPosition;
public static Vector3 LastHitDirection;
```
Updated on every hit for use in properties and VS.

**Key methods:**
| Method | Description |
|--------|-------------|
| `GetSpeed(args)` | Returns `AttackSpeed` from per-phase speeds |
| `GetDuration(speed, args)` | Returns `AttackDuration` from animation length, phase ratios, and speeds |
| `GetPhasesDilatedRatios(speed)` | Returns speed-dilated phase ratios |
| `CanCancel(t, speed)` | Returns true if `t` is outside the cancel window |
| `CanUseRootMotionPosition(t, speed)` | Returns true if root motion position is allowed at `t` |
| `CanUseRootMotionRotation(t, speed)` | Same for rotation |
| `MotionWarpingRatio(t, speed, args)` | Returns [0..1] warp ratio, or -1 if outside range |
| `GetMotionWarp()` | Returns the `ClipMeleeMotionWarping` clip if present |
| `Run(character, duration, speed, cancel, args)` | Plays the skill — runs `OnStart`, starts gesture animation, runs sequence |
| `Stop(character, cancel, args)` | Stops the skill — runs `OnFinish`, stops animation, cancels |
| `CanHit(args)` / `CanBlock(args)` / `CanParry(args)` | Condition checks |
| `OnHit(args, point, direction)` | Hit connection callback — plays sound, spawns effect, hit pause, runs `OnHit` |
| `OnStrike(args)` | Strike phase sound |
| `OnBlocked(args, input)` / `OnParried(args, input)` | Block/parry sound + reaction on parried |

### `SkillCharge`
```csharp
public class SkillCharge { StateData State; int Layer; }
```
Defines the charge hold animation state (default layer: `Combat.DEFAULT_LAYER_CHARGE`).

### `SkillStrike`
| Field | Type | Description |
|-------|------|-------------|
| `m_Direction` | MeleeDirection | Hit push direction |
| `m_Predictions` | int | Sub-steps for collision detection (≥1) |
| `m_UseStrikers` | MeleeStrikers | All, None, or ById |
| `m_Id` | IdString | Striker ID for `ById` filtering |
| `UseStriker(Striker)` | bool | Evaluates whether to use a given striker |

### `SkillTrail`
| Field | Type | Description |
|-------|------|-------------|
| `m_IsActive` | bool | Enable/disable trail for this skill |
| `m_Length` | EnablerFloat | Override trail length |
| `m_Quads` | EnablerInt | Override trail resolution |
| `m_Material` | EnablerMaterial | Override trail material |

### `SkillEffects`
| Field | Type | Description |
|-------|------|-------------|
| `m_SoundUse/Strike/Hit/Blocked/Parried` | PropertyGetAudio | Per-event audio clips |
| `m_HitEffect` | PropertyGetGameObject | Impact VFX prefab |
| `m_HitPause` | bool | Enable hit pause |
| `m_HitPauseTimeScale/Delay/Duration` | float | Hit pause parameters |
| `m_TimeScale` | SkillTimeMode | Unscaled or CasterTime |

Constants: `POOL_COUNT = 5`, `POOL_DURATION = 5f`, `PITCH = (0.9f, 1.1f)`.

Static: `GetRotation(Vector3 direction)` returns a `Quaternion` facing opposite to the hit direction.

---

## 7. Strikers

### `IStrikerShape`
```csharp
public interface IStrikerShape {
    void Start(Transform transform);
    void Stop(Transform transform);
    List<StrikeOutput> Collect(Transform, LayerMask, int predictions);
    void OnDrawGizmos(Transform transform);
}
```

### `TStrikerShape` (abstract base)
Implements sweep collision detection with interpolation. Each frame stores `m_PreviousPosition/Rotation` and `m_CurrentPosition/Rotation`. `Collect()` casts the shape at `predictions` sub-steps between previous and current transforms, deduplicating results.

| Abstract methods to implement |
|--|
| `Cast(position, rotation, layerMask)` → hit count |
| `GetPoint(hit, position, rotation)` → contact point |
| `DrawGizmos(position, rotation)` |

### `StrikerCapsule`
| Field | Type | Description |
|-------|------|-------------|
| `m_Position` | Vector3 | Local offset |
| `m_Height` | float | Capsule height |
| `m_Radius` | float | Capsule radius |
| `m_Direction` | enum {X, Y, Z} | Capsule axis |
| Uses `Physics.OverlapCapsuleNonAlloc` | | |

### `StrikerSphere`
| Field | Type | Description |
|-------|------|-------------|
| `m_Position` | Vector3 | Local offset |
| `m_Radius` | float | Sphere radius |
| Uses `Physics.OverlapSphereNonAlloc` | | |

### `StrikeOutput`
```csharp
public readonly struct StrikeOutput(GameObject gameObject, Vector3 point)
```
Used for equality comparison by GameObject reference.

---

## 8. Trails

### `Trail` (`Classes/Trails/Trail.cs`)
Manages a mesh-based weapon trail rendered via `Graphics.RenderMesh`.

| Field | Type | Description |
|-------|------|-------------|
| `m_PointA` / `m_PointB` | Vector3 | Edge points (local to striker) |
| `m_Quads` | int | Resolution (default 32) |
| `m_Length` | float | Trail length in world units (default 2) |
| `m_Material` | Material | Render material |
| Defaults | | `DEFAULT_QUADS = 32`, `DEFAULT_LENGTH = 2f` |

| Method | Description |
|--------|-------------|
| `EdgeA` / `EdgeB` | World-space edge positions |
| `Start(character, skill)` | Begin trail generation |
| `Stop()` | Start fade-out (0.15s) |
| `Update()` | Called from `Striker.LateUpdate()` — updates arc and mesh |
| `Visibility` | 0 = inactive, 1 = running, fade lerp during fading |

**States:** `Inactive` → `Running` → `Fading`

### `TrailArc` (internal)
Records knot points each frame and uses Catmull-Rom interpolation to produce a smooth ribbon of `Segment` structs. Each segment has `PointA` and `PointB` (the two edges).

### `TrailMesh` (internal)
Builds a dynamic `Mesh` from `Trail.Segments`:
- Vertices: each segment produces 2 vertices (A, B)
- UVs: horizontal slice of [0..1] along the trail length
- Triangles: quad strip topology
- `Mesh.MarkDynamic()` for efficient updates

---

## 9. Sequence System

### `MeleeSequence` (`Classes/Sequence/MeleeSequence.cs`)
Extends `Sequence` with 6 tracks:

| Index | Track Type | Constant |
|-------|-----------|----------|
| 0 | `TrackMeleePhases` | `TRACK_PHASES` |
| 1 | `TrackMeleeCancel` | `TRACK_CANCEL` |
| 2 | `TrackMeleeRootMotionPosition` | `TRACK_ROOT_MOTION_POSITION` |
| 3 | `TrackMeleeRootMotionRotation` | `TRACK_ROOT_MOTION_ROTATION` |
| 4 | `TrackMeleeMotionWarping` | `TRACK_MOTION_WARPING` |
| 5 | `TrackDefault` | `TRACK_INSTRUCTIONS` |

| Method | Description |
|--------|-------------|
| `Run(mode, speed, duration, animation, cancellable, args)` | Executes the sequence |
| `Cancel(args)` | Cancels the running sequence |
| `GetPhasesRatios()` | Raw phase ratios from `ClipMeleePhases` |
| `GetPhasesDilatedRatios(speed)` | Speed-adjusted phase ratios |
| `GetDilated(t, speed)` | Normalizes time `t` [0..1] through speed dilation |
| `Duration` | Returns `m_Duration.Total` |

### Clip Types

#### `ClipMeleePhases`
Defines the attack's anticipation/strike/recovery window ratios. Properties `DurationToStart`, `Duration`, `DurationToEnd` are inherited from `Clip`.

**Track colors:** Connection left = blue, middle = green, right = yellow.

#### `ClipMeleeCancel`
Defines a cancel window. When the attack time is within `[TimeStart, TimeEnd]`, cancellation is blocked (inverted logic via `Skill.CanCancel()`).

Defaults: `Time = DEFAULT_TIME - DEFAULT_PAD`, `Duration = DEFAULT_DURATION + DEFAULT_PAD * 2f`.

#### `ClipMeleeRootMotionPosition`
Single-point clip. After the clip's `TimeStart`, root motion position is disabled.

#### `ClipMeleeRootMotionRotation`
Same as position track but for rotation.

#### `ClipMeleeMotionWarping`
Range clip that enables motion warping during its time range.

| Field | Type | Description |
|-------|------|-------------|
| `m_Conditions` | RunConditionsList | Conditions to enable warping |
| `m_Easing` | Easing.Type | Easing function for the lerp |
| `m_Self` | PropertyGetLocation | Warp target location for the character |
| `m_Target` | PropertyGetLocation | Warp target location for the attacking target |

| Method | Description |
|--------|-------------|
| `CheckConditions(args)` | Evaluates the conditions |
| `GetLocationSelf(args)` | Returns character's warp destination |
| `GetLocationTarget(args)` | Returns target's warp destination |

Default self location: `GetLocationMeleeSelfToTarget` (self → target direction).
Default target location: `Location.None`.

### Track Types

| Track | Color | TrackType | Visual |
|-------|-------|-----------|--------|
| `TrackMeleePhases` | Blue/Green/Yellow | Range | — |
| `TrackMeleeCancel` | Red | Range | Custom cancel icon |
| `TrackMeleeRootMotionPosition` | Yellow | Single | Custom position icon |
| `TrackMeleeRootMotionRotation` | Teal | Single | Custom rotation icon |
| `TrackMeleeMotionWarping` | Purple | Range | — |

All melee tracks allow only one clip (`TrackAddType.OnlyOne`).
