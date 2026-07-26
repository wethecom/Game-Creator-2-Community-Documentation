# UI Components

**Namespace:** `GameCreator.Runtime.Perception.UnityUI`

---

## Progress Bar Classes

### `TProgressSection` (`UI/Classes/TProgressSection.cs`)
Abstract base class for progress bar visualization. Composed of multiple visual elements that update based on a ratio.

**Serialized Fields:**
| Field | Type | Description |
|---|---|---|
| `m_Fill` | `Image` | Fill image (fillAmount = ratio) |
| `m_Alpha` | `Graphic` | Alpha changes with ratio |
| `m_Scale` | `RectTransform` | Scale set to (ratio, ratio, ratio) |
| `m_Right` | `RectTransform` | Right-edge anchor expands inward |
| `m_Left` | `RectTransform` | Left-edge anchor expands inward |
| `m_Top` | `RectTransform` | Top-edge anchor expands downward |
| `m_Bottom` | `RectTransform` | Bottom-edge anchor expands upward |
| `m_Percent` | `TextReference` | Displays `ratio * 100` as integer |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Refresh` | `void Refresh(float ratio, bool above)` | Updates all visual elements |

### `ProgressAmbient` → `TProgressSection`
Subclass for ambient noise (din) display. No additional members.

### `ProgressAwareness` → `TProgressSection`
Subclass for awareness display. No additional members.

### `ProgressLuminance` → `TProgressSection`
Subclass for luminance display. No additional members.

### `ProgressSmell` → `TProgressSection`
Subclass for scent display. No additional members.

### `ProgressNoise` → `TProgressSection`
Subclass for noise display. Adds an audible indicator.

**Additional Serialized Fields:**
| Field | Type | Description |
|---|---|---|
| `m_ActiveIfAudible` | `GameObject` | Active when noise ratio > 0 and `above` flag is true |

**Overrides:**
| Method | Description |
|---|---|
| `Refresh(float ratio, bool above)` | Calls base, then toggles `m_ActiveIfAudible` based on `ratio > epsilon && above` |

---

## UI Components

### `IndicatorAwarenessUI` (`UI/Components/IndicatorAwarenessUI.cs`)
HUD indicator system that shows awareness of nearby Perception components targeting the player (or a specified target). Renders on a Canvas using a prefab per tracked perception.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Camera` | `PropertyGetGameObject` | Main Camera | Camera for world-to-screen conversion |
| `m_Target` | `PropertyGetGameObject` | Player | The object being tracked by other agents |
| `m_Radius` | `PropertyGetDecimal` | `15` | Search radius for nearby Perception components |
| `m_ColorNone` | `PropertyGetColor` | White | Indicator color when awareness = None |
| `m_ColorSuspicious` | `PropertyGetColor` | Yellow | Indicator color when awareness = Suspicious |
| `m_ColorAlert` | `PropertyGetColor` | Yellow | Indicator color when awareness = Alert |
| `m_ColorAware` | `PropertyGetColor` | Red | Indicator color when awareness = Aware |
| `m_Prefab` | `GameObject` | — | Prefab for each indicator item |
| `m_Content` | `RectTransform` | — | Content area for indicator items |
| `m_KeepInBounds` | `bool` | `false` | Keep indicators within the content rect |
| `m_Filter` | `ConditionList` | — | Additional conditions to filter perceptions |

**Behavior (`LateUpdate`):**
1. Gets the target (e.g., player) from `m_Target`
2. Queries `SpatialHashPerception.Find()` within `m_Radius` of the target
3. Filters out the target's own Perception, then applies `m_Filter` conditions
4. Sorts remaining perceptions by distance
5. Rebuilds UI children from the prefab
6. For each perception: converts world position to screen space, clamps, positions the indicator
7. If `m_KeepInBounds` is enabled, offsets positions that would overflow the content rect
8. Calls `IndicatorAwarenessItemUI.Refresh()` with awareness value, color and rotation

---

### `IndicatorAwarenessItemUI` (`UI/Components/IndicatorAwarenessItemUI.cs`)
Individual indicator item, instantiated by `IndicatorAwarenessUI` for each perceived agent.

**Serialized Fields:**
| Field | Type | Description |
|---|---|---|
| `m_Color` | `Graphic` | Graphic whose color is set to the awareness color |
| `m_Opacity` | `CanvasGroup` | Alpha set to awareness value |
| `m_ActiveIfNotZero` | `GameObject` | Active if awareness > threshold |
| `m_ActiveIfSuspicious` | `GameObject` | Active if stage = Suspicious |
| `m_ActiveIfAlert` | `GameObject` | Active if stage = Alert |
| `m_ActiveIfAware` | `GameObject` | Active if stage = Aware |
| `m_ActiveIfOnscreen` | `GameObject` | Active if target is on screen |
| `m_ActiveIfOffscreen` | `GameObject` | Active if target is off screen |
| `m_RotateTo` | `RectTransform` | Rotates to point toward the target on screen |
| `m_Awareness` | `ProgressAwareness` | Optional progress bar |

**Public Methods:**
| Method | Signature | Description |
|---|---|---|
| `Refresh` | `void Refresh(float awareness, Color color, bool onScreen, float rotation)` | Updates all visual elements |

---

### `LuminanceUI` (`UI/Components/LuminanceUI.cs`)
Displays the luminance at a target's position with lit/dim progress bars and smooth interpolation.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Target` | `PropertyGetGameObject` | Player | Object whose luminance is measured |
| `m_MinIntensity` | `float` | `0` | Minimum of the displayed range |
| `m_MaxIntensity` | `float` | `1` | Maximum of the displayed range |
| `m_SmoothTime` | `float` | `1` | Smoothing time for value changes |
| `m_Update` | `UpdateInterval` | `EveryFrame` | Update frequency |
| `m_Interval` | `PropertyGetDecimal` | `1` | Interval between updates (for Interval mode) |
| `m_Lit` | `ProgressLuminance` | — | Lit progress bar |
| `m_Dim` | `ProgressLuminance` | — | Dim (inverse) progress bar |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Luminance` | `float` | Current luminance at target position (`LuminanceManager.Instance.LuminanceAt(target)`) |

**Behavior (`LateUpdate`):**
1. Updates `m_LuminanceValue` target (smoothed with `AnimFloat`)
2. Computes `ratioLit = InverseLerp(minIntensity, maxIntensity, currentValue)`
3. Refreshes `m_Lit` with `ratioLit` and `m_Dim` with `1 - ratioLit`

---

### `NoiseUI` (`UI/Components/NoiseUI.cs`)
Displays ambient din and active noise levels for a Perception component.

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | Player | The Perception component |
| `m_MinIntensity` | `float` | `0` | Minimum of the displayed range |
| `m_MaxIntensity` | `float` | `1` | Maximum of the displayed range |
| `m_Time` | `TimeMode` | GameTime | Time mode for interval updates |
| `m_Update` | `UpdateInterval` | `EveryFrame` | Update frequency |
| `m_Interval` | `PropertyGetDecimal` | `1` | Interval between updates |
| `m_Din` | `ProgressAmbient` | — | Ambient din progress bar |
| `m_Noise` | `ProgressNoise` | — | Active noise progress bar |

**Behavior (`LateUpdate`):**
1. Smooths din value toward `HearManager.Instance.DinFor(perception)` (0.25s decay)
2. Gets `SensorHear.HighestIntensity` for the noise level
3. Refreshes `m_Din` with `ratioDin` and `m_Noise` with `ratioNoise` and `ratioNoise >= ratioDin` (audibility flag)

---

### `SmellUI` (`UI/Components/SmellUI.cs`)
Displays scent intensity for a Perception component.

**Inner Enum: `ScentType`:**
| Value | Description |
|---|---|
| `All` | Display max intensity across all scent tags |
| `Specific` | Display intensity for a specific scent tag |

**Serialized Fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | Player | The Perception component |
| `m_MinIntensity` | `float` | `0` | Minimum of the displayed range |
| `m_MaxIntensity` | `float` | `1` | Maximum of the displayed range |
| `m_SmoothTime` | `float` | `1` | Smoothing time |
| `m_Update` | `UpdateInterval` | `EveryFrame` | Update frequency |
| `m_Interval` | `PropertyGetDecimal` | `1` | Interval between updates |
| `m_Scents` | `ScentType` | `All` | Whether to show all scents or a specific one |
| `m_Scent` | `PropertyGetString` | `"my-scent-tag"` | Specific scent tag (for `Specific` mode) |
| `m_Smell` | `ProgressSmell` | — | Scent progress bar |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `Intensity` | `float` | Returns `SensorSmell.GetIntensity()` (all) or `GetIntensity(tag)` (specific) |

**Behavior (`LateUpdate`):**
1. Smooths scent value toward `Intensity` target using `AnimFloat`
2. Computes `ratioSmell = InverseLerp(minIntensity, maxIntensity, currentValue)`
3. Refreshes `m_Smell` with the ratio
