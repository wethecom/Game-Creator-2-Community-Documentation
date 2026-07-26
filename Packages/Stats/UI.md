# UI Components

**Namespace:** `GameCreator.Runtime.Stats.UnityUI`

## Overview

The Stats package provides Unity UI components for displaying and interacting with attributes, stats, formulas, and status effects. All components live under the `GameCreator/Runtime/Stats/UI/UnityUI/` folder.

---

## UICommon

**File:** `UI/UnityUI/Classes/UICommon.cs`

Shared UI element references used by multiple components.

| Field | Type | Description |
|-------|------|-------------|
| `m_Icon` | `Image` | Icon display |
| `m_Color` | `Graphic` | Color tint target |
| `m_Name` | `TextReference` | Name text |
| `m_Acronym` | `TextReference` | Acronym text |
| `m_Description` | `TextReference` | Description text |

---

## AttributeUI

**File:** `UI/UnityUI/Components/AttributeUI.cs`

**AddComponentMenu:** `Game Creator/UI/Stats/Attribute UI`

Displays a single attribute with animated fill bar and unit breakdown.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Target` | `PropertyGetGameObject` | Target GameObject with Traits |
| `m_Attribute` | `Attribute` | The attribute to display |
| `m_Common` | `UICommon` | Icon, color, name, acronym, description |
| `m_Format` | `string` | Numeric format string (default `"0"`) |
| `m_Value` | `TextReference` | Current value |
| `m_Percentage` | `TextReference` | Value as percentage |
| `m_MaxValue` | `TextReference` | Maximum value |
| `m_MinValue` | `TextReference` | Minimum value |
| `m_ImageFill` | `Image` | Radial/bar fill for ratio |
| `m_ScaleX` | `RectTransform` | X-axis scale for ratio |
| `m_ScaleY` | `RectTransform` | Y-axis scale for ratio |
| `m_UnitContainer` | `RectTransform` | Container for unit prefabs |
| `m_UnitPrefab` | `GameObject` | Prefab for each attribute unit (heart, mana orb, etc.) |
| `m_UnitMode` | `UnitMode` | `KeepEmptyUnits` or `HideEmptyUnits` |
| `m_UnitValue` | `float` | Value each unit represents |
| `m_WhenIncrement` | `bool` | Enable stall/transition on increase |
| `m_WhenDecrement` | `bool` | Enable stall/transition on decrease |
| `m_StallDuration` | `float` | Delay before fill bar starts animating |
| `m_TransitionDuration` | `float` | Duration of fill bar animation |

### Runtime Properties

| Property | Type | Description |
|----------|------|-------------|
| `Target` | `GameObject` | Setter — changes the target and refreshes |
| `Attribute` | `Attribute` | Setter — changes the displayed attribute |

### Animation System

The UI uses an `AnimFloat` to smoothly transition the fill bar. When the attribute value changes:

1. The raw ratio moves instantly
2. The displayed ratio waits `m_StallDuration`
3. The displayed ratio animates over `m_TransitionDuration`

This creates a "delayed catch-up" effect common in RPG health bars.

### Unit System

When `m_UnitContainer` and `m_UnitPrefab` are set, the UI creates child `AttributeUnitUI` instances:

```
Number of units = Ceil(MaxValue / UnitValue)
Each unit shows: fill = Clamp01(currentValue / UnitValue - unitIndex)
```

### Public Methods

| Method | Description |
|--------|-------------|
| `Repaint()` | Forces an immediate refresh of all values and progress |
| `CreateFrom(Image)` | Static factory — creates an AttributeUI from an existing Image |

### Lifecycle

- `Awake()` — Initializes `Args` and `AnimFloat`
- `Start()` — Refreshes and sets `IsInitialized`
- `OnEnable()` — Refreshes values
- `OnDisable()` — Unsubscribes from events
- `Update()` — Updates target tracking and animation

**Events used:** `Traits.EventChange`, `RuntimeAttributes.EventChange`

---

## AttributeUnitUI

**File:** `UI/UnityUI/Components/AttributeUnitUI.cs`

**AddComponentMenu:** `Game Creator/UI/Stats/Attribute Unit UI`

A single unit within an AttributeUI (e.g., one heart in a heart-container health bar).

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Common` | `UICommon` | Icon, color, name, acronym, description |
| `m_ImageFillMax` | `Image` | Background fill (max value) |
| `m_ImageFillCurrent` | `Image` | Foreground fill (current value) |
| `m_Scale` | `RectTransform` | Scale transform (multiplied by current value) |

### Public Methods

| Method | Description |
|--------|-------------|
| `Refresh(Attribute, float maxValue, float currentValue, Args)` | Updates all visuals |

---

## StatUI

**File:** `UI/UnityUI/Components/StatUI.cs`

**AddComponentMenu:** `Game Creator/UI/Stats/Stat UI`

Displays a single stat with base value, modifiers breakdown, and value.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Target` | `PropertyGetGameObject` | Target with Traits |
| `m_Stat` | `Stat` | The stat to display |
| `m_Common` | `UICommon` | Icon, color, name, acronym, description |
| `m_Format` | `string` | Numeric format |
| `m_Value` | `TextReference` | Computed stat value |
| `m_Base` | `TextReference` | Base value |
| `m_Modifiers` | `TextReference` | Modifier contribution (formatted as `+#;-#;0`) |
| `m_RatioFill` | `Image` | Fill bar for value |
| `m_ActiveIfModifiers` | `GameObject` | Shown when modifiers exist |
| `m_ActiveIfNotModifiers` | `GameObject` | Shown when no modifiers |

### Public Methods

| Method | Description |
|--------|-------------|
| `Repaint()` | Forces refresh |
| `CreateFrom(Text)` | Static factory from a Text component |

**Events used:** `RuntimeStats.EventChange`

---

## FormulaUI

**File:** `UI/UnityUI/Components/FormulaUI.cs`

**AddComponentMenu:** `Game Creator/UI/Stats/Formula UI`

Evaluates and displays a Formula's result.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Source` | `PropertyGetGameObject` | Source for formula parameters |
| `m_Target` | `PropertyGetGameObject` | Target for formula parameters |
| `m_Formula` | `Formula` | The formula to evaluate |
| `m_Format` | `string` | Numeric format |
| `m_Value` | `TextReference` | Result text |
| `m_RatioFill` | `Image` | Fill bar for result |

### Public Methods

| Method | Description |
|--------|-------------|
| `Repaint()` | Forces re-evaluation and refresh |
| `CreateFrom(Text)` | Static factory |

**Events used:** `RuntimeStats.EventChange` on both source and target

---

## StatusEffectUI

**File:** `UI/UnityUI/Components/StatusEffectUI.cs`

**AddComponentMenu:** `Game Creator/UI/Stats/Status Effect UI`

Displays a single active status effect with timer.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Common` | `UICommon` | Icon, color, name, acronym, description |
| `m_Count` | `TextReference` | Stack count |
| `m_RemainingTime` | `TextReference` | Time remaining text |
| `m_FormatRemainingTime` | `string` | Time format (default `"0.##"`) |
| `m_ImageFill` | `Image` | Fill for remaining time |
| `m_ScaleX` | `RectTransform` | X scale for remaining time |
| `m_ScaleY` | `RectTransform` | Y scale for remaining time |

### Public Methods

| Method | Description |
|--------|-------------|
| `Target(Traits, IdString)` | Sets the traits and status effect to display |
| `Repaint()` | Refreshes all values |

### Update Loop

Each frame, reads `RuntimeStatusEffectValue` at stack index 0 and updates:
- Fill amount (`1 - Progress`)
- Remaining time text

---

## StatusEffectListUI

**File:** `UI/UnityUI/Components/StatusEffectListUI.cs`

**AddComponentMenu:** `Game Creator/UI/Stats/Status Effect List UI`

Displays all active status effects on a target using prefab instances.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Target` | `PropertyGetGameObject` | Target with Traits |
| `m_Types` | `StatusEffectTypeMask` | Which types to show (Positive, Negative, Neutral) |
| `m_ShowHidden` | `bool` | Whether to show hidden effects |
| `m_Container` | `RectTransform` | Parent for status effect UI instances |
| `m_PrefabStatusEffect` | `GameObject` | Prefab (must have `StatusEffectUI` component) |

### Runtime Behavior

On each change event:
1. Gets the active list from `RuntimeStatusEffects`
2. Filters by type mask and hidden flag
3. Creates new `StatusEffectUI` instances for new effects
4. Updates existing instances
5. Destroys instances for removed effects

### Public Methods

| Method | Description |
|--------|-------------|
| `Target` (setter) | Changes the target and refreshes |

**Events used:** `RuntimeStatusEffects.EventChange`
