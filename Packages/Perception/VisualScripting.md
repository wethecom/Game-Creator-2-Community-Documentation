# Visual Scripting Integrations

**Namespace:** `GameCreator.Runtime.Perception`

---

## Conditions

### Awareness

#### `ConditionPerceptionAwareness` — Compare Awareness
**Category:** `Perception/Compare Awareness`

Compares a target's awareness value against a reference.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `PropertyGetGameObject` | Tracked target |
| `Value` | `CompareDouble` | Comparison (e.g., ≥ 0.5) |

#### `ConditionPerceptionAwareStage` — In Awareness Stage
**Category:** `Perception/In Awareness Stage`

Returns true if the target's awareness stage matches any of the specified stages.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `PropertyGetGameObject` | Tracked target |
| `Stage` | `AwareMask` | Stage mask (bitwise comparison) |

### Evidence

#### `ConditionPerceptionIsEvidenceTampered` — Is Evidence Tampered
**Category:** `Perception/Evidence/Is Evidence Tampered`

Checks if an Evidence component's tampered state is true.

| Parameter | Type | Description |
|---|---|---|
| `Evidence` | `PropertyGetGameObject` | The Evidence component |

### Hear

#### `ConditionCanHearNoise` — Can Hear Noise
**Category:** `Perception/Hear/Can Hear Noise`

Tests whether a Perception component would be able to hear a noise stimulus at a given position with given parameters (without actually emitting it).

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Position` | `PropertyGetPosition` | Noise origin |
| `Radius` | `PropertyGetDecimal` | Noise radius |
| `Intensity` | `PropertyGetDecimal` | Noise intensity |

#### `ConditionHearsNoiseTag` — Hears Noise Tag
**Category:** `Perception/Hear/Hears Noise Tag`

Checks the intensity of a specific noise tag being heard.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Noise Tag` | `PropertyGetString` | Noise tag to check |
| `Value` | `CompareDouble` | Comparison for the intensity |

### See

#### `ConditionPerceptionCanSee` — Can See
**Category:** `Perception/See/Can See`

Instant line-of-sight check between a Perception's optics and a target.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `PropertyGetGameObject` | Target to check |

#### `ConditionPerceptionLuminance` — Compare Luminance At
**Category:** `Perception/See/Compare Luminance At`

Compares the luminance at a target's position against a reference.

| Parameter | Type | Description |
|---|---|---|
| `Target` | `PropertyGetGameObject` | Position to sample |
| `Value` | `CompareDouble` | Comparison |

### Smell

#### `ConditionCanSmellScent` — Can Smell Scent
**Category:** `Perception/Smell/Can Smell Scent`

Tests whether a Perception would smell a given scent stimulus.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Position` | `PropertyGetPosition` | Scent origin |
| `Radius` | `PropertyGetDecimal` | Scent radius |
| `Intensity` | `PropertyGetDecimal` | Scent intensity |

#### `ConditionSmellsScentTag` — Smells Scent Tag
**Category:** `Perception/Smell/Smells Scent Tag`

Checks the intensity of a specific scent tag being smelled.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Scent Tag` | `PropertyGetString` | Scent tag to check |
| `Value` | `CompareDouble` | Comparison |

---

## Events

### Awareness Events

#### `EventPerceptionOnAwarenessLevel` — On Change Awareness Level
**Category:** `Perception/On Change Awareness Level`

Fires when any target's awareness value changes.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `CompareGameObjectOrAny` | Target filter |

#### `EventPerceptionOnAwarenessStage` — On Change Awareness Stage
**Category:** `Perception/On Change Awareness Stage`

Fires when a target's awareness crosses into or out of specified stages.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `CompareGameObjectOrAny` | Target filter |
| `Stage` | `AwareMask` | Stage(s) that trigger |
| `When` | `OnIncrease` / `OnDecrease` / `Both` | Direction of change |

#### `EventPerceptionRelayedAwareness` — On Relayed Awareness
**Category:** `Perception/Awareness/On Relayed Awareness`

Fires when this Perception receives awareness knowledge from another agent.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The receiving Perception |

### Evidence Events

#### `EventPerceptionEvidenceTamper` — On Tamper Evidence
**Category:** `Perception/Evidence/On Tamper Evidence`

Fires when an Evidence component is tampered or restored.

| Parameter | Type | Description |
|---|---|---|
| `Evidence` | `PropertyGetGameObject` | The Evidence component |
| `State` | `Any` / `OnTamper` / `OnRestore` | Filter |

#### `EventPerceptionNoticeEvidence` — On Notice Evidence
**Category:** `Perception/Evidence/On Notice Evidence`

Fires when a Perception notices a new tampered evidence.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Tag` | `CompareStringOrAny` | Evidence tag filter |

#### `EventPerceptionRelayedEvidence` — On Relayed Evidence
**Category:** `Perception/Evidence/On Relayed Evidence`

Fires when this Perception receives evidence knowledge from another agent.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The receiving Perception |

### Feel Events

#### `EventPerceptionOnFeel` — On Feel
**Category:** `Perception/Feel/On Feel`

Fires every frame the Perception sensor "feels" a tracked target within range. Can fire multiple times per frame for multiple targets.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `CompareGameObjectOrAny` | Target filter |

### Hear Events

#### `EventPerceptionOnHear` — On Hear
**Category:** `Perception/Hear/On Hear`

Fires when the Perception hears a noise above the audible threshold.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Noise` | `CompareStringOrAny` | Noise tag filter |

### See Events

#### `EventPerceptionOnSee` — On See
**Category:** `Perception/See/On See`

Fires each frame a tracked target is visible within the view frustum.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `CompareGameObjectOrAny` | Target filter |

### Smell Events

#### `EventPerceptionOnSmell` — On Smell
**Category:** `Perception/Smell/On Smell`

Fires when the Perception smells a scent. Checked each frame via `OnUpdate`, iterating all active scent traces.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Scent` | `CompareStringOrAny` | Scent tag filter |

---

## Instructions

### Track / Untrack

#### `InstructionPerceptionTrack` — Track Awareness
**Category:** `Perception/Track Awareness`

Starts tracking a target.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Track` | `PropertyGetGameObject` | Target to track |

#### `InstructionPerceptionUntrack` — Untrack Awareness
**Category:** `Perception/Untrack Awareness`

Stops tracking a target and resets awareness.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Untrack` | `PropertyGetGameObject` | Target to untrack |

### Awareness Instructions

#### `TInstructionPerceptionAwareness` — Abstract Base
Shared parameters for add/subtract/relay instructions.

| Parameter | Type | Description |
|---|---|---|
| `Perception` | `PropertyGetGameObject` | The Perception component |
| `Target` | `PropertyGetGameObject` | Target or receiving Perception |

#### `InstructionPerceptionAwarenessAdd` — Increase Awareness
**Category:** `Perception/Awareness/Increase Awareness`

Adds awareness to a target, optionally capped at a max level.

| Parameter | Type | Description |
|---|---|---|
| `Increment` | `PropertyGetDecimal` | Amount to add |
| `Maximum Level` | `PropertyGetDecimal` | Cap |

#### `InstructionPerceptionAwarenessSubtract` — Decrease Awareness
**Category:** `Perception/Awareness/Decrease Awareness`

Subtracts awareness from a target.

| Parameter | Type | Description |
|---|---|---|
| `Decrement` | `PropertyGetDecimal` | Amount to subtract |

#### `InstructionPerceptionAwarenessRelay` — Relay Awareness Knowledge
**Category:** `Perception/Awareness/Relay Awareness Knowledge`

Copies higher awareness values from one Perception to another.

| Parameter | Type | Description |
|---|---|---|
| `Perception` (source) | `PropertyGetGameObject` | Transmitting Perception |
| `Target` (destination) | `PropertyGetGameObject` | Receiving Perception |

### Evidence Instructions

#### `InstructionPerceptionEvidenceTamper` — Tamper Evidence
**Category:** `Perception/Evidence/Tamper Evidence`

Sets an Evidence component's `IsTampered = true`.

| Parameter | Type | Description |
|---|---|---|
| `Evidence` | `PropertyGetGameObject` | Evidence to tamper |

#### `InstructionPerceptionEvidenceRestore` — Restore Evidence
**Category:** `Perception/Evidence/Restore Evidence`

Sets an Evidence component's `IsTampered = false`.

| Parameter | Type | Description |
|---|---|---|
| `Evidence` | `PropertyGetGameObject` | Evidence to restore |

#### `InstructionPerceptionEvidenceRelay` — Relay Evidence Knowledge
**Category:** `Perception/Evidence/Relay Evidence Knowledge`

Copies known evidence tags from one Perception to another.

| Parameter | Type | Description |
|---|---|---|
| `Source` | `PropertyGetGameObject` | Transmitting Perception |
| `Target` | `PropertyGetGameObject` | Receiving Perception |

### Hear Instructions

#### `InstructionPerceptionEmitNoise` — Emit Noise
**Category:** `Perception/Hear/Emit Noise`

Emits a noise stimulus that propagates to all nearby Perception components.

| Parameter | Type | Description |
|---|---|---|
| `Position` | `PropertyGetPosition` | Noise origin |
| `Radius` | `PropertyGetDecimal` | Propagation radius |
| `Tag` | `PropertyGetString` | Noise identifier |
| `Intensity` | `PropertyGetDecimal` | Noise strength |

**Flow:**
1. Adds gizmo visualization
2. Queries `SpatialHashPerception.Find(position, radius)`
3. For each nearby Perception, calls `SensorHear.OnReceiveNoise(stimulus)`

#### `InstructionPerceptionGlobalDin` — Global Din
**Category:** `Perception/Hear/Global Din`

Sets the global ambient noise level with optional transition.

| Parameter | Type | Description |
|---|---|---|
| `Din` | `PropertyGetDecimal` | Target value |
| `Transition` | `Transition` | Duration and easing |

### See Instructions

#### `InstructionPerceptionAmbientLuminance` — Change Global Luminance
**Category:** `Perception/See/Change Global Luminance`

Sets the global ambient luminance with optional transition.

| Parameter | Type | Description |
|---|---|---|
| `Luminance` | `PropertyGetDecimal` | Target value |
| `Transition` | `Transition` | Duration and easing |

### Smell Instructions

#### `InstructionPerceptionEmitScent` — Emit Scent
**Category:** `Perception/Smell/Emit Scent`

Emits a scent from a source GameObject.

| Parameter | Type | Description |
|---|---|---|
| `Source` | `PropertyGetGameObject` | Emitting object |
| `Tag` | `PropertyGetString` | Scent identifier |
| `Dispel Duration` | `PropertyGetDecimal` | Time to fade |
| `Intensity` | `PropertyGetDecimal` | Strength (diffusion rate in UI label) |

#### `InstructionPerceptionDissipation` — Set Dissipation
**Category:** `Perception/Smell/Set Dissipation`

Sets the global scent dissipation factor with optional transition.

| Parameter | Type | Description |
|---|---|---|
| `Dissipation` | `PropertyGetDecimal` | Target value (≥ 0). Higher values increase scent duration. |
| `Transition` | `Transition` | Duration and easing |
