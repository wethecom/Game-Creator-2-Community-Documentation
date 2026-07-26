# Sense System

**Namespace:** `GameCreator.Runtime.Perception`

---

## Architecture

Senses follow a polymorphic pipeline pattern. `SensorList` holds an array of `TSensor` instances. `Perception` calls `SensorList.Update()` each frame, which iterates all sensors calling their `Update()` and `FixedUpdate()`.

```
SensorList (polymorphic array)
  ├── SensorSee      ─── detects tracked targets via line-of-sight, luminance, and optics
  ├── SensorFeel     ─── detects nearby tracked targets within radius (sixth-sense)
  ├── SensorHear     ─── receives noise stimuli, checks audibility against din threshold
  └── SensorSmell    ─── detects nearby scent particles via spatial hash
```

All sensors derive from `TSensor` which extends `TPolymorphicItem<TSensor>`, so they appear in the Unity Inspector as a reorderable polymorphic list.

---

## `TSensor` (`Classes/Senses/TSensor.cs`)
Abstract base class for all sensor types.

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Active` | `bool` | Toggle sensor on/off at runtime |
| `Perception` | `Perception` | Owner Perception component |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Enable` | `void Enable(Perception perception)` | Called when the Perception enables |
| `Disable` | `void Disable(Perception perception)` | Called when the Perception disables |
| `Update` | `void Update()` | Calls `OnUpdate()` if active and enabled |
| `FixedUpdate` | `void FixedUpdate()` | Calls `OnFixedUpdate()` if active and enabled |
| `DrawGizmos` | `void DrawGizmos(Perception perception)` | Calls `OnDrawGizmos()` if active and enabled |

**Abstract Methods:**
| Method | Description |
|---|---|
| `OnUpdate()` | Per-frame update logic |
| `OnFixedUpdate()` | Fixed-rate update logic |
| `OnDrawGizmos(Perception)` | Editor visualization |

---

## `SensorList` (`Classes/Senses/SensorList.cs`)
Holds the array of sensors and delegates lifecycle calls.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Sensors` | `TSensor[]` | `[SensorSee, SensorFeel, SensorHear, SensorSmell]` | The sensor instances |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Get<T>` | `T Get<T>() where T : TSensor` | Finds the first enabled sensor of type `T` |
| `Enable` | `void Enable(Perception perception)` | Initializes all sensors |
| `Disable` | `void Disable(Perception perception)` | Shuts down all sensors |
| `Update` | `void Update()` | Updates all sensors |
| `FixedUpdate` | `void FixedUpdate()` | Fixed-updates all sensors |

---

## `SensorFeel` (`Classes/Senses/Collection/Feel/SensorFeel.cs`)
Sixth-sense proximity detection. Detects tracked targets within a radius with line-of-sight check.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Update` | `UpdateMode` | `EveryFrame` | Update strategy |
| `m_Interval` | `PropertyGetDecimal` | Random range | Interval between checks (for Interval mode) |
| `m_DetectionSpeed` | `PropertyGetDecimal` | `1` | Awareness added per second |
| `m_Radius` | `PropertyGetDecimal` | `1` | Detection radius |
| `m_LayerMask` | `LayerMask` | `DefaultRaycastLayers` | Which layers block feel detection |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventFeel` | `Action<GameObject>` | Fired each time a target is felt |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Run` | `void Run(float deltaTime)` | Manually triggers an update (for `Manual` mode) |
| `CanFeel` | `bool CanFeel(GameObject target)` | Checks if a target is within radius and has line-of-sight |

**Behavior:**
- On each update, iterates all tracked targets
- For each target within radius with line-of-sight, adds `detectionSpeed * deltaTime` awareness
- Fires `EventFeel` per detected target
- Raycast ignores triggers; the target's own colliders and the perception's own colliders are excluded

---

## `SensorHear` (`Classes/Senses/Collection/Hear/SensorHear.cs`)
Hearing sense. Receives `StimulusNoise` objects and evaluates whether they are audible over the current din.

**Internal Class: `Noise`**
| Property | Type | Description |
|---|---|---|
| `Intensity` | `float` | Current intensity (decays over time) |
| `Position` | `Vector3` | Last heard position |
| `Update(float decay)` | — | Reduces intensity by decay |

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_UseObstruction` | `EnablerLayerMask` | — | Layer mask for noise obstructions |
| `m_MinIntensity` | `PropertyGetDecimal` | `0` | Minimum intensity to be heard |
| `m_MaxIntensity` | `PropertyGetDecimal` | `1` | Maximum intensity threshold |
| `m_DecayTime` | `PropertyGetDecimal` | `2` | Seconds for noise to decay to zero |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `DecayTime` | `float` | Decay time as float |
| `HighestIntensity` | `float` | Highest intensity across all noise tags |
| `LastNoiseReceived` | `StimulusNoise` | Most recent stimulus that was above the hearing threshold |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventReceiveNoise` | `Action<string, float>` | Any noise stimulus received (tag, intensity) |
| `EventHearNoise` | `Action<string>` | Only when noise is audible (above threshold) |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `GetIntensity` | `float GetIntensity(string noiseTag)` | Current intensity for a noise tag |
| `GetPositionLastHeard` | `Vector3 GetPositionLastHeard(string noiseTag)` | Last position of a noise tag |
| `CanHear` | `bool CanHear(StimulusNoise stimulus)` | Tests if a stimulus is audible (without registering it) |
| `OnReceiveNoise` | `void OnReceiveNoise(StimulusNoise stimulus)` | Processes a stimulus: registers it, fires events |

**Audibility Check:**
1. Obstruction damping is subtracted from stimulus intensity
2. Din (global + local) must be below stimulus intensity
3. Stimulus intensity must be between `minIntensity` and `maxIntensity`

**Update:** Each frame, all registered noise intensities decay by `deltaTime / decayTime`.

---

## `SensorSee` (`Classes/Senses/Collection/See/SensorSee.cs`)
Vision sense. Evaluates tracked targets and evidence objects against a configurable view frustum with luminance and occlusion checks.

**Internal Struct: `Optometry`**
| Field | Type | Description |
|---|---|---|
| `opticsPosition` | `Vector3` | Eye position |
| `opticsRotation` | `Quaternion` | Eye rotation |
| `dimThreshold` | `float` | Minimum luminance to see at all |
| `litThreshold` | `float` | Luminance for full visibility |
| `primaryRadius` | `float` | Full-visibility radius |
| `peripheralRadius` | `float` | Peripheral extension radius |
| `primaryAngleHalf` | `float` | Half-angle of primary vision |
| `peripheralAngleHalf` | `float` | Half-angle of peripheral vision |
| `primaryHeightHalf` | `float` | Half-height of primary vision |
| `peripheralHeightHalf` | `float` | Half-height of peripheral vision |

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Update` | `UpdateMode` | `EveryFrame` | Update strategy |
| `m_Interval` | `PropertyGetDecimal` | Random | Interval between updates |
| `m_DetectionSpeed` | `PropertyGetDecimal` | `1` | Awareness added per second per visibility score |
| `m_LayerMask` | `LayerMask` | `Default` | Layers blocking vision |
| `m_Optics` | `PropertyGetGameObject` | `Self` | Object whose transform is used as eye position |
| `m_OffsetPosition` | `Vector3` | `(0,0,0)` | Position offset from optics |
| `m_OffsetRotation` | `Vector3` | `(0,0,0)` | Rotation offset from optics |
| `m_UseLuminance` | `bool` | `true` | Whether luminance affects visibility |
| `m_DimThreshold` | `PropertyGetDecimal` | `0.25` | Minimum luminance to see |
| `m_LitThreshold` | `PropertyGetDecimal` | `0.75` | Full-visibility luminance |
| `m_PrimaryAngle` | `PropertyGetDecimal` | `120` | Primary field of view (degrees) |
| `m_PrimaryRadius` | `PropertyGetDecimal` | `3` | Primary vision range |
| `m_PrimaryHeight` | `PropertyGetDecimal` | `2.5` | Primary vision height |
| `m_PeripheralRadius` | `PropertyGetDecimal` | `2` | Peripheral extension range |
| `m_PeripheralAngle` | `PropertyGetDecimal` | `120` | Peripheral angle extension |
| `m_PeripheralHeight` | `PropertyGetDecimal` | `0` | Peripheral height extension |

**Events:**
| Event | Signature | Description |
|---|---|---|
| `EventSee` | `Action<GameObject>` | Fired each time a tracked target is seen |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `OpticsPosition` | `Vector3` | Computed eye position with offset |
| `OpticsRotation` | `Quaternion` | Computed eye rotation with offset |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Run` | `void Run(float deltaTime)` | Manual update trigger |
| `GetPositionLastSeen` | `Vector3 GetPositionLastSeen(GameObject target)` | Last known position of a target |
| `CanSee` | `bool CanSee(GameObject target)` | Instant line-of-sight check |

**Scoring Algorithm (`CalculateScore`):**
1. Transform target position into local optics space
2. Compute separate scores for distance, angle, and height (primary vs peripheral)
3. Use minimum of the three scores
4. Subtract `Camouflage.GetSightDamp()` if the target has a Camouflage component
5. Check occlusion (raycast with `m_LayerMask`):
   - If a non-`Obstruction` collider blocks → occlusion = 1 (completely blocked)
   - If `Obstruction` components are hit → sum their sight damping (capped at 1)
6. Apply luminance: if below `dimThreshold` → invisible; between dim/lit → lerp score
7. Return final score

**Evidence Detection:**
- Queries `SpatialHashEvidence` for evidence within range
- For each evidence whose tampered state differs from what the perception knows: checks visibility score and calls `InvestigateEvidence()`

---

## `SensorSmell` (`Classes/Senses/Collection/Smell/SensorSmell.cs`)
Olfactory sense. Samples nearby scent objects from `SpatialHashScent` and computes intensity per scent tag.

**Struct: `Trace`**
| Field | Type | Description |
|---|---|---|
| `ScentId` | `int` | Instance ID of the detected Scent |
| `Score` | `float` | Computed intensity |
| `Tag` | `string` | Scent tag |

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Update` | `UpdateMode` | `EveryFrame` | Update strategy |
| `m_Interval` | `PropertyGetDecimal` | Random | Interval between updates |
| `m_Radius` | `PropertyGetDecimal` | `5` | Smell detection radius |
| `m_UseObstruction` | `EnablerLayerMask` | — | Obstruction layer mask |
| `m_MinIntensity` | `PropertyGetDecimal` | `0` | Minimum intensity to register a scent |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `MinIntensity` | `float` | Minimum intensity threshold |
| `Traces` | `IEnumerable<Trace>` | All active scent traces |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `CanSmell` | `bool CanSmell(StimulusScent stimulus)` | Test if a scent stimulus would be smelled |
| `Run` | `void Run()` | Manual update trigger |
| `GetIntensity` | `float GetIntensity()` | Highest intensity across all scent tags |
| `GetIntensity(string)` | `float GetIntensity(string scentTag)` | Intensity for a specific scent tag |
| `GetScentId` | `int GetScentId(string scentTag)` | Scent instance ID for a tag |
| `GetMostIntenseScent` | `string GetMostIntenseScent()` | Tag with the highest intensity |

**Scoring Algorithm (per scent):**
1. Distance-based: `scentRadius = detectionRadius * scent.Ratio`
2. If distance > scentRadius → skip
3. Score = `(1 - distance/scentRadius) * (1 - scent.Ratio)`
4. Subtract obstruction scent damping if enabled
5. Must be ≥ `minIntensity`

**Update:** Clears all stored scents each frame, then queries `SpatialHashScent.Find()` and re-evaluates all nearby scent objects. Uses the `Ratio` property of each `Scent` (which accounts for global dissipation).
