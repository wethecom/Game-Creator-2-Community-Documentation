# GameCreator Perception Package

**Namespace:** `GameCreator.Runtime.Perception`
**Assembly:** `GameCreator.Runtime.Perception`

---

## Architecture Overview

The Perception system uses a layered architecture where a `Perception` MonoBehaviour acts as the entry point, delegating to a `Cortex` (awareness aggregation) and a `SensorList` (sense pipeline). Global managers (`HearManager`, `LuminanceManager`, `SmellManager`) provide cross-agent environmental data. Spatial hashes enable efficient neighbor queries for stimuli and evidence.

```
┌───────────────────────────────────────────────────────────┐
│                    Perception (MonoBehaviour)              │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                    Cortex                            │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐  ┌──────┐  │  │
│  │  │ Tracker  │ │ Tracker  │ │ Tracker  │  │ ...  │  │  │
│  │  │ (Target) │ │ (Target) │ │ (Target) │  │      │  │  │
│  │  └──────────┘ └──────────┘ └──────────┘  └──────┘  │  │
│  └─────────────────────────────────────────────────────┘  │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                  SensorList                          │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │  │
│  │  │SensorSee │ │SensorFeel│ │SensorHear│ │Sensor  │ │  │
│  │  │          │ │          │ │          │ │Smell   │ │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘ │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
         │                    │                  │
         ▼                    ▼                  ▼
  SpatialHashPerception  SpatialHashEvidence  SpatialHashScent
         │                    │                  │
         ▼                    ▼                  ▼
  HearManager           Evidence            SmellManager
  LuminanceManager                          (Scent pooling)
```

### Data Flow

1. **Sensors** (`SensorSee`, `SensorFeel`, `SensorHear`, `SensorSmell`) run each frame via `SensorList.Update()`
2. Sensors query spatial hashes (`SpatialHashPerception`, `SpatialHashEvidence`, `SpatialHashScent`) for nearby objects
3. When a sensor detects something, it calls `Perception.AddAwareness()` or `Perception.InvestigateEvidence()`
4. The `Cortex` updates all `Tracker`s each frame, applying forget/decay logic
5. `Cortex` fires events (`EventChangeAwarenessLevel`, `EventChangeAwarenessStage`, etc.) which bubble through `Perception`

---

## Enums

### `AwareStage`
```csharp
public enum AwareStage
{
    None       = 1 << 0,
    Suspicious = 1 << 1,
    Alert      = 1 << 2,
    Aware      = 1 << 3
}
```
Defines the four awareness stages. Uses bit-shifted values for mask comparisons.

- **None** (0.00–0.05): Target not detected
- **Suspicious** (0.05–0.50): Something seems off
- **Alert** (0.50–0.95): Target is being watched
- **Aware** (0.95–1.00): Target fully detected

### `AwareMask`
```csharp
[Flags]
public enum AwareMask
{
    None       = AwareStage.None,
    Suspicious = AwareStage.Suspicious,
    Alert      = AwareStage.Alert,
    Aware      = AwareStage.Aware
}
```
A `[Flags]` enum used to test awareness stages via bitwise AND. Allows checking multiple stages at once.

### `UpdateMode`
```csharp
public enum UpdateMode
{
    EveryFrame,  // Update every FixedUpdate
    Interval,    // Update at a configurable interval
    Manual       // Only update when Run() is called
}
```

### `UpdateInterval`
```csharp
public enum UpdateInterval
{
    EveryFrame,
    Interval
}
```

---

## Components

### `Perception` (`Components/Perception.cs`)
The central perception component. Attach to any agent that needs to perceive the world.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_CanForget` | `bool` | `false` | If true, awareness decays over time |
| `m_Duration` | `PropertyGetDecimal` | `30` | How long awareness persists before forgetting |
| `m_ForgetSpeed` | `PropertyGetDecimal` | `0.5` | Rate of awareness decay per second |
| `m_ForgetDelay` | `PropertyGetDecimal` | `1` | Delay before forgetting begins |
| `m_Sensors` | `SensorList` | — | The list of sensor components |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `AwareDuration` | `float` | Duration before forgetting starts (or `float.MaxValue` if forgetting disabled) |
| `ForgetSpeed` | `float` | Decay rate |
| `ForgetDelay` | `float` | Delay before decay |
| `TrackerList` | `IReadOnlyDictionary<int, Tracker>` | All current trackers, keyed by target instance ID |
| `EvidenceTags` | `IEnumerable<string>` | Tags of all known evidence |
| `LastNoticedEvidence` | `GameObject` | The last evidence this agent noticed |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventAwarenessChange` | `Action` | Fired on any awareness change |
| `EventNoticeEvidence` | `Action<GameObject>` | Fired when a new evidence is noticed |
| `EventRelayedEvidence` | `Action<GameObject>` | Fired when evidence is received from another agent |
| `EventChangeAwarenessLevel` | `Action<GameObject, float>` | Fired when a target's awareness level changes |
| `EventChangeAwarenessStage` | `Action<GameObject, AwareStage>` | Fired when a target crosses a stage threshold |
| `EventRelayedAwareness` | `Action<GameObject>` | Fired when awareness is received from another agent |
| `EventTrack` | `Action<GameObject>` | Fired when a new target is tracked |
| `EventUntrack` | `Action<GameObject>` | Fired when tracking stops |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetTracker` | `Tracker GetTracker(GameObject target)` | Returns the `Tracker` for a target, or null |
| `SetAwareness` | `bool SetAwareness(GameObject target, float value)` | Sets absolute awareness value (clamped 0–1) |
| `AddAwareness` | `bool AddAwareness(GameObject target, float value, float maxAwareness = 1f)` | Increases awareness, capped at `maxAwareness` |
| `SubtractAwareness` | `bool SubtractAwareness(GameObject target, float value)` | Decreases awareness |
| `RelayAwareness` | `void RelayAwareness(Perception other)` | Copies higher awareness values to another Perception |
| `GetSensor<T>` | `T GetSensor<T>() where T : TSensor` | Gets a sensor of type T |
| `Track` | `void Track(GameObject target)` | Start tracking a target |
| `Untrack` | `void Untrack(GameObject target)` | Stop tracking a target |
| `IsTracking` | `bool IsTracking(GameObject target)` | Check if target is tracked |
| `GetEvidence` | `bool GetEvidence(string evidenceTag)` | Check if an evidence tag is known |
| `SetEvidence` | `void SetEvidence(string evidenceTag)` | Mark an evidence tag as known |
| `InvestigateEvidence` | `void InvestigateEvidence(Evidence evidence)` | Process an Evidence component (checks tampered state) |
| `RelayEvidence` | `void RelayEvidence(Perception other)` | Copy known evidence to another Perception |

---

### `Camouflage` (`Components/Camouflage.cs`)
Reduces sight detection for the host game object.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_SightDamping` | `PropertyGetDecimal` | `0.5` | Amount subtracted from visual detection score |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetSightDamp` | `float GetSightDamp(GameObject target)` | Returns the damping value for a specific perceiver |

---

### `Din` (`Components/Din.cs`)
Ambient noise emitter (e.g., wind, machinery). Registers with `HearManager` and provides noise levels that mask other noises.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Radius` | `float` | `5` | Radius of the din |
| `m_RollOff` | `int` (0–12) | `3` | Roll-off curve index (ExpoIn→ExpoOut) |
| `m_UseObstruction` | `EnablerLayerMask` | — | Layer mask for obstruction, disabled by default |
| `m_Level` | `PropertyGetDecimal` | `0.75` | Maximum din intensity |
| `m_AudioSource` | `AudioSource` | — | Optional linked audio source |
| `m_Volume` | `float` | `1` | Volume multiplier for the audio source |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetValue` | `float GetValue(Perception perception)` | Returns the din intensity at the perception's position |

---

### `Evidence` (`Components/Evidence.cs`)
An interactable clue that agents can notice through sight, noise, or smell.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Tag` | `PropertyGetString` | `"my-evidence-tag"` | Identifier for this evidence |
| `m_OnSight` | `bool` | `true` | Can be noticed visually |
| `m_EmitNoise` | `bool` | `false` | Emits noise when tampered |
| `m_NoiseRadius` | `PropertyGetDecimal` | `5` | Noise emission radius |
| `m_NoiseLevel` | `PropertyGetDecimal` | `1` | Noise emission level |
| `m_EmitScent` | `bool` | `false` | Emits scent when tampered |
| `m_ScentInterval` | `PropertyGetDecimal` | `1` | Seconds between scent emissions |
| `m_ScentRadius` | `PropertyGetDecimal` | `3` | Scent emission radius |
| `m_ScentLevel` | `PropertyGetDecimal` | `1` | Scent emission level |
| `m_StartTampered` | `bool` | `false` | Starts in tampered state |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `SensorSee` | `bool` | Whether sight sensor can detect this |
| `SensorHear` | `bool` | Whether hearing sensor can detect noise |
| `SensorSmell` | `bool` | Whether smell sensor can detect scent |
| `IsTampered` | `bool` | Whether the evidence has been altered |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventChange` | `Action` | Fired when tampered state changes |
| `EventTamper` | `Action` | Fired specifically when tampered |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetTag` | `string GetTag(GameObject target)` | Returns the evidence tag, evaluated with target context |

---

### `Luminance` (`Components/Luminance.cs`)
Links a Unity `Light` to the perception system. Requires a `Light` component.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Multiplier` | `PropertyGetDecimal` | `1` | Intensity multiplier |
| `m_LayerMask` | `LayerMask` | `DefaultRaycastLayers` | Layers checked for obstruction |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `IntensityTo` | `float IntensityTo(Transform target)` | Returns the light intensity reaching a target, accounting for obstructions |

Supports `Spot`, `Directional`, and `Point` light types. `Rectangle` and `Disc` throw exceptions.

---

### `Obstruction` (`Components/Obstruction.cs`)
Blocks or dampens sensory detection. Place on colliders that should obstruct sight, noise, or scent.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_SightDamping` | `PropertyGetDecimal` | `1` | Sight obstruction value |
| `m_NoiseDamping` | `PropertyGetDecimal` | `1` | Noise obstruction value |
| `m_ScentDamping` | `PropertyGetDecimal` | `1` | Scent obstruction value |

**Instance Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetSightDamp` | `float GetSightDamp(GameObject target)` | Obstruction value for sight |
| `GetNoiseDamp` | `float GetNoiseDamp(GameObject target)` | Obstruction value for noise |
| `GetScentDamp` | `float GetScentDamp(GameObject target)` | Obstruction value for scent |

**Static Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetNoiseDamp` | `float GetNoiseDamp(Vector3 position, GameObject receiver, LayerMask layerMask)` | Raycasts from position to receiver, summing obstruction values |
| `GetScentDamp` | `float GetScentDamp(Vector3 position, GameObject receiver, LayerMask layerMask)` | Same as above for scent |

---

## Awareness System

### `Cortex` (`Classes/Awareness/Cortex.cs`)
Internal class that aggregates all sensor input into awareness trackers. Manages the dictionary of `Tracker` instances and the set of known evidence tags.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `TrackerList` | `IReadOnlyDictionary<int, Tracker>` | All trackers, keyed by target `GetInstanceID()` |
| `Evidences` | `Dictionary<string, bool>` | Known evidence tags and their tampered state |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventAwarenessTrack` | `Action<GameObject>` | Target started tracking |
| `EventAwarenessUntrack` | `Action<GameObject>` | Target stopped tracking |
| `EventAwarenessChangeLevel` | `Action<GameObject, float>` | Awareness value changed |
| `EventAwarenessChangeStage` | `Action<GameObject, AwareStage>` | Awareness stage changed |
| `EventNoticeEvidence` | `Action<GameObject>` | New evidence noticed |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Enable` | `void Enable(Perception perception)` | Enables all trackers |
| `Disable` | `void Disable(Perception perception)` | Disables all trackers |
| `Track` | `void Track(Perception perception, GameObject target)` | Adds a new tracker for a target |
| `Untrack` | `void Untrack(GameObject target)` | Removes a tracker |
| `IsTracking` | `bool IsTracking(GameObject target)` | Check if target has a tracker |
| `GetAwareness` | `Tracker GetAwareness(GameObject target)` | Get the tracker for a target |
| `InvestigateEvidence` | `void InvestigateEvidence(Evidence evidence)` | Process evidence, updating the cortex's evidence state |
| `Update` | `void Update()` | Updates all trackers each frame |
| `DrawGizmos` | `void DrawGizmos(Perception perception)` | Draws lines from perception to tracked targets |

### `Tracker` (`Classes/Awareness/Tracker.cs`)
Tracks awareness of a single target for a single Perception component.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Awareness` | `float` | Awareness value (0–1, clamped) |
| `Target` | `GameObject` | The tracked game object |
| `Stage` | `AwareStage` | Current awareness stage (derived from value) |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventChangeAwareness` | `Action<GameObject, float>` | Fired when value changes |
| `EventChangeStage` | `Action<GameObject, AwareStage>` | Fired when stage changes |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Update` | `void Update()` | Applies forget/decay logic |
| `GetStage` | `static AwareStage GetStage(float awareness)` | Maps a float to an `AwareStage` |

**Stage Thresholds:**
| Stage | Range |
|---|---|
| `None` | ≤ 0.05 |
| `Suspicious` | ≤ 0.50 |
| `Alert` | ≤ 0.95 |
| `Aware` | > 0.95 |

**Forget Logic (in `Update`)**
- If `AwareStage.Aware`: forget delay = `max(ForgetDelay, AwareDuration)`
- Otherwise: forget delay = `ForgetDelay`
- After the delay, awareness decays at `ForgetSpeed` per second

---

## Global Managers

### `HearManager` (`Classes/Managers/HearManager.cs`)
Singleton that manages global ambient noise (din) and local din emitters.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `GlobalDin` | `float` | Global ambient noise level. Setting it fires `EventChangeGlobalDin` |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventChangeGlobalDin` | `Action` | Fired when global din changes |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `InsertLocalDin` | `void InsertLocalDin(Din din)` | Register a local din emitter |
| `RemoveLocalDin` | `void RemoveLocalDin(Din din)` | Unregister a local din emitter |
| `DinFor` | `float DinFor(Perception perception)` | Returns the max of global din and nearest local din at the perception's position |
| `AddGizmoNoise` | `void AddGizmoNoise(Vector3 point, float radius, float duration = 1f)` | Visualizes a noise burst in the editor |

---

### `LuminanceManager` (`Classes/Managers/LuminanceManager.cs`)
Singleton that manages all `Luminance` components and computes total light at any point.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `AmbientIntensity` | `float` | Global ambient light level |
| `Instances` | `IReadOnlyDictionary<int, Luminance>` | All registered `Luminance` components |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Insert` | `void Insert(Luminance instance)` | Register a light source |
| `Remove` | `void Remove(Luminance instance)` | Unregister a light source |
| `LuminanceAt` | `float LuminanceAt(Transform target)` | Computes total light at target position (cached per frame) |

---

### `SmellManager` (`Classes/Managers/SmellManager.cs`)
Singleton that manages scent emission, pooling, and dissipation.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Dissipation` | `float` | Global dissipation factor (≥ 0). Higher values slow scent decay. Setting fires `EventChangeDissipation` |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Emit` | `void Emit(GameObject source, string scentTag, float duration, float level)` | Emits a new scent from a source |
| `GetScent` | `Scent GetScent(string scentTag, int scentId)` | Gets a specific active scent by tag and ID |

The manager maintains a pool of `Scent` objects per tag, reusing completed scents. Each scent is linked to its source and tracks the "next" scent in sequence for trail-following.
