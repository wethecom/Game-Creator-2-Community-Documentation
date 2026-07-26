# Stimulus System, Evidence, Scent, and Spatial Hashes

**Namespace:** `GameCreator.Runtime.Perception`

---

## Stimulus System

Stimuli are data structures passed between the world and sensors. They carry position, radius, intensity, and an identifying tag.

### `IStimulus` (`Classes/Stimulus/IStimulus.cs`)
```csharp
public interface IStimulus
{
    string Tag { get; }
    Vector3 Position { get; }
    float Radius { get; }
    float Intensity { get; }
}
```

### `StimulusNoise` (`Classes/Stimulus/StimulusNoise.cs`)
Immutable struct (except `Intensity`) implementing `IStimulus`.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Tag` | `string` | Noise identifier |
| `Position` | `Vector3` | Origin of the noise |
| `Radius` | `float` | Maximum range |
| `Intensity` | `float` | Strength (can be decreased via `DecreaseIntensity`) |

**Constructor:**
```csharp
public StimulusNoise(string tag, Vector3 position, float radius, float intensity)
```

**Methods:**
| Method | Description |
|---|---|
| `DecreaseIntensity(float amount)` | Reduces intensity (used by obstruction damping) |

### `StimulusScent` (`Classes/Stimulus/StimulusScent.cs`)
Immutable struct implementing `IStimulus`.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Tag` | `string` | Scent identifier |
| `Position` | `Vector3` | Origin of the scent |
| `Radius` | `float` | Maximum range |
| `Intensity` | `float` | Strength |

**Constructor:**
```csharp
public StimulusScent(string tag, Vector3 position, float radius, float intensity)
```

---

## Scent System

### `Scent` (`Classes/Scent/Scent.cs`)
A MonoBehaviour that represents an active scent particle in the world. Created and managed by `SmellManager`.

**Serialized (internal) Fields:**
| Field | Type | Description |
|---|---|---|
| `m_ScentTag` | `string` | Identifier tag |
| `m_Source` | `GameObject` | The original emitter |
| `m_Duration` | `float` | Base duration before dissipating |
| `m_Level` | `float` | Intensity level |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `StartTime` | `float` | When the scent began |
| `NextScentId` | `int` | ID of the next scent in this trail (or `SCENT_ID_NONE`) |
| `ScentTag` | `string` | The scent tag |
| `Source` | `GameObject` | The original source object |
| `Ratio` | `float` | Normalized age: `(Time.time - StartTime) / (duration / (1 + Dissipation))` |

**Constants:**
| Constant | Value | Description |
|---|---|---|
| `SCENT_ID_NONE` | `0` | Sentinel for "no next scent" |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Create` | `static Scent Create(string scentTag, Transform parent, GameObject source)` | Factory method that creates a new Scent GameObject |
| `Run` | `void Run(float duration, float level, Action<Scent> onComplete)` | Activates and starts the scent lifecycle |

**Lifecycle:**
1. Created by `SmellManager.Scents.Emit()` via pool
2. `Run()` is called with duration, level, and completion callback
3. Each frame checks `Ratio > 1f` → deactivates self (which calls `OnDisable` → invokes callback → returns to pool)
4. `Ratio` accounts for global `Dissipation` factor:
   ```
   effectiveDuration = duration / (1 + SmellManager.Instance.Dissipation)
   ratio = (time - startTime) / effectiveDuration
   ```
5. Registers in `SpatialHashScent` on enable, removes on disable

---

## Evidence System

### `Evidence` (`Components/Evidence.cs`)
Mark any GameObject as a clue that agents can detect through sight, noise, or smell when tampered.

See [Perception.md](Perception.md) for serialized fields.

**Stimulus Emission Flow (when tampered):**

**Noise emission (`UpdateNoise`):**
```
Evidence.UpdateNoise()
  → HearManager.AddGizmoNoise(vis)
  → SpatialHashPerception.Find(position, radius)
  → for each Perception nearby:
      → SensorHear.CanHear(StimulusNoise)
      → if audible → Perception.InvestigateEvidence(this)
```

**Scent emission (`UpdateScent`):**
```
Evidence.UpdateScent()  [at m_ScentInterval rate]
  → SpatialHashPerception.Find(position, radius)
  → for each Perception nearby:
      → SensorSmell.CanSmell(StimulusScent)
      → if smellable → Perception.InvestigateEvidence(this)
```

**Tag Evaluation:** Evidence tags support per-perceiver targeting via `GetTag(GameObject target)`, allowing different agents to see different tags.

---

## Spatial Hash Structures

All three spatial hash wrappers follow the same pattern. They wrap `GameCreator.Runtime.Common.SpatialHash` and are initialized on subsystem registration.

Common interface:
```csharp
public static void Insert(ISpatialHash spatialHash)
public static void Remove(ISpatialHash spatialHash)
public static void Find(Vector3 point, float radius, List<ISpatialHash> results, ISpatialHash except = null)
```

### `SpatialHashPerception` (`Classes/Structures/SpatialHashPerception.cs`)
Stores all active `Perception` components. Used by:
- `SensorSee` to find nearby tracked perceptions
- `Evidence` (noise/scent) to find nearby perceptions to alert
- `InstructionPerceptionEmitNoise` to find recipients
- `IndicatorAwarenessUI` to find perceptions near the player

### `SpatialHashEvidence` (`Classes/Structures/SpatialHashEvidence.cs`)
Stores all active `Evidence` components. Used by:
- `SensorSee` to find evidence objects in view range

### `SpatialHashScent` (`Classes/Structures/SpatialHashScent.cs`)
Stores all active `Scent` particles. Used by:
- `SensorSmell` to find nearby scents

---

## Memory System

### `MemoryEvidences` (`Memories/MemoryEvidences.cs`)
A `Memory` component for GameCreator's save/load system. Serializes the list of known evidence tags.

**Category:** `Perception/Evidences`

**Flow:**
- `GetToken()` → creates `TokenEvidences` from `Perception.EvidenceTags`
- `OnRemember()` → restores evidence tags via `Perception.SetEvidence()`

### `TokenEvidences` (`Memories/TokenEvidences.cs`)
A `Token` that stores an array of evidence tag strings that have been noticed by a Perception component.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `List` | `string[]` | Array of evidence tags |
