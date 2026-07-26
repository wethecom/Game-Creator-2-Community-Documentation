# Quests UI — Unity UI Components

**Namespace:** `GameCreator.Runtime.Quests.UnityUI`  
**Assembly:** `GameCreator.Runtime.Quests`

---

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                   UI Data Flow                                  │
│                                                                │
│  Journal (MonoBehaviour)                                       │
│    │  EventQuestChange                                         │
│    │  EventTaskChange                                          │
│    │  EventTaskValueChange                                     │
│    ▼                                                           │
│  ┌─────────────────┐   ┌──────────────────┐                    │
│  │  QuestListUI     │   │  SelectedQuestUI │                    │
│  │  └─QuestUI[]     │   │  └─TaskUI[]      │                    │
│  │    └─TaskUI[]    │   └──────────────────┘                    │
│  └─────────────────┘                                           │
│  ┌─────────────────┐   ┌──────────────────┐                    │
│  │  CompassUI       │   │  IndicatorsUI    │                    │
│  │  └─CompassItemUI │   │  └─IndicatorItemUI│                   │
│  └─────────────────┘   └──────────────────┘                    │
│  ┌─────────────────┐                                           │
│  │  MinimapUI       │                                           │
│  │  └─MinimapItemUI │                                           │
│  └─────────────────┘                                           │
└────────────────────────────────────────────────────────────────┘
```

Every UI component listens to journal events and rebuilds its children when quest/task state changes. `TQuestUI` and `TTaskUI` are the abstract base classes that bind text, color, sprite, and nested task lists.

---

## Base Classes

### `TQuestUI` (`Components/TQuestUI.cs`)

Abstract base for any UI element displaying a single quest.

**Inspector fields:**
| Field | Type | Description |
|---|---|---|
| `m_Title` | `TextReference` | Quest title text |
| `m_Description` | `TextReference` | Quest description text |
| `m_Color` | `Graphic` | Graphic tinted by quest color |
| `m_Sprite` | `Image` | Image showing quest sprite |
| `m_StyleGraphics` | `FormatQuestUI` | State/selection/tracking graphics |
| `m_ActiveElements` | `ActiveQuestUI` | Conditional active-state GameObjects |
| `m_Interactions` | `InteractionQuestUI` | Button/selectable wiring |
| `m_Show` | `StateFlags` | Which task states to display (default: Active) |
| `m_ShowHidden` | `bool` | Show hidden tasks |
| `m_TasksContent` | `RectTransform` | Container for task item instances |
| `m_TaskPrefab` | `GameObject` | Prefab for each task |

**Properties:**
```csharp
Journal Journal   → currently bound journal
Quest Quest       → currently bound quest
```

**Methods:**
```csharp
protected void Refresh(Journal journal, Quest quest)
    → binds journal/quest, updates title/description/color/sprite, subscribes to EventTaskChange
void ToggleTracking()    → calls QuestUI.ToggleTracking
void Select()            → calls QuestUI.SelectQuestUI
void Deselect()          → calls QuestUI.DeselectQuestUI
```

`RefreshTasks()` rebuilds the `m_TasksContent` children, filtering by `m_Show` state mask and `m_ShowHidden`.

### `TTaskUI` (`Components/TTaskUI.cs`)

Abstract base for any UI element displaying a single task.

**Inspector fields:**
| Field | Type | Description |
|---|---|---|
| `m_Title` | `TextReference` | Task name text |
| `m_Description` | `TextReference` | Task description text |
| `m_Color` | `Graphic` | Graphic tinted by task color |
| `m_Sprite` | `Image` | Image showing task sprite |
| `m_CountTo` | `TextReference` | Max counter value text |
| `m_CurrentCount` | `TextReference` | Current counter value text |
| `m_FillCounter` | `Image` | Fill bar for counter progress |
| `m_StyleGraphics` | `FormatTaskUI` | State/selection graphics |
| `m_ActiveElements` | `ActiveTaskUI` | Conditional active-state GameObjects |
| `m_Interactions` | `InteractionsTaskUI` | Selectable wiring |
| `m_Show` | `StateFlags` | Which subtask states to display |
| `m_ShowHidden` | `bool` | Show hidden subtasks |
| `m_SubtasksContent` | `RectTransform` | Container for subtask instances |
| `m_SubtaskPrefab` | `GameObject` | Prefab for each subtask |

**Properties:**
```csharp
Journal Journal   → currently bound journal
Quest Quest       → currently bound quest
int TaskId        → currently bound task ID
```

**Methods:**
```csharp
protected void Refresh(Journal journal, Quest quest, int taskId)
    → binds journal/quest/task, updates all fields, subscribes to EventTaskValueChange
void Select()     → calls TaskUI.SelectTaskUI
void Deselect()   → calls TaskUI.DeselectTaskUI
```

`RefreshCounters()` updates the count-to / current-count / fill bar when `UseCounter ≠ None`.
`RefreshTasks()` rebuilds subtask content children (recursive).

---

## Concrete Components

### `QuestUI` (`Components/QuestUI.cs`)

Concrete `TQuestUI` with static selection event system.

```csharp
static event Action<Journal, Quest> EventSelect
static Quest UI_LastQuestSelected           → the last selected quest (or null)

static void ToggleTracking(Journal journal, Quest quest)
static void SelectQuestUI(Journal journal, Quest quest)
static void DeselectQuestUI()
```

### `TaskUI` (`Components/TaskUI.cs`)

Concrete `TTaskUI` with static selection event system.

```csharp
static event Action<Journal, Quest, int> EventSelect
static Quest UI_LastTaskQuestSelected
static int UI_LastTaskTaskSelected

static void SelectTaskUI(Journal journal, Quest quest, int taskId)
static void DeselectTaskUI()
```

### `QuestListUI` (`Components/QuestListUI.cs`)

Master quest list. Subscribes to `Journal.EventQuestChange`.

**Inspector fields:**
| Field | Type | Description |
|---|---|---|
| `m_Journal` | `PropertyGetGameObject` | Source of the Journal (default: Player) |
| `m_Filter` | `FilterQuests` | Quest filtering rules |
| `m_Content` | `RectTransform` | Container for quest prefab instances |
| `m_Prefab` | `GameObject` | Prefab (must have `QuestUI`) |

**Property:**
```csharp
StateFlags Show { get; set; }    → get/set filter state mask, triggers RefreshUI
```

### `SelectedQuestUI` (`Components/SelectedQuestUI.cs`)

A `TQuestUI` that automatically follows `QuestUI.EventSelect`. When a quest is selected, it binds to it and subscribes to `EventQuestChange`. Also shows/hides `m_ActiveIfSelected` GameObject.

### `SelectedTaskUI` (`Components/SelectedTaskUI.cs`)

A `TTaskUI` that automatically follows `TaskUI.EventSelect`. Shows/hides `m_ActiveIfSelected`.

### `QuestListUITab` (`Components/QuestListUITab.cs`)

A tab button that filters a `QuestListUI` by a specific `StateFlags` value. Implements `IPointerClickHandler` and `ISubmitHandler`. Highlights `m_ActiveFilter` when its filter is the active one.

---

## World-Space Indicators

### `CompassUI` (`Components/CompassUI.cs`)

Displays points of interest on a horizontal compass bar.

**Inspector fields:**
| Field | Type | Description |
|---|---|---|
| `m_Character` | `PropertyGetGameObject` | Origin for distance calc |
| `m_Camera` | `PropertyGetGameObject` | Camera for forward direction |
| `m_FieldOfView` | `PropertyGetDecimal` | Visible angle (default: 180) |
| `m_Layers` | `InterestLayer` | Which layers to show |
| `m_Prefab` | `GameObject` | Item prefab (must have `CompassItemUI`) |
| `m_Content` | `RectTransform` | Container |
| `m_HiddenQuests` | `bool` | Show hidden quest POIs |
| `m_HideUntracked` | `bool` | Hide untracked quest POIs |

Each frame it sorts all active `TSpotPoi` instances by distance, projects to a 1D compass position based on camera-relative angle, and instantiates/updates `CompassItemUI`.

### `CompassItemUI` (`Components/CompassItemUI.cs`)

Single item on the compass.

| Field | Type | Description |
|---|---|---|
| `m_Text` | `TextReference` | POI name |
| `m_Sprite` | `Image` | POI sprite |
| `m_Color` | `Graphic` | POI color tint |
| `m_Mode` | `OpacityMode` | `FadeByDistance` / `FadeByDirection` / `Both` |
| `m_Opacity` | `CanvasGroup` | Opacity control |
| `m_Distance` | `TextReference` | Distance label |
| `m_Multiplier` | `PropertyGetDecimal` | Distance multiplier (default: 1) |
| `m_Unit` | `PropertyGetString` | Distance unit suffix (default: "m") |

### `IndicatorsUI` (`Components/IndicatorsUI.cs`)

Screen-space indicators pointing to POIs (onscreen and offscreen).

| Field | Type | Description |
|---|---|---|
| `m_Camera` | `PropertyGetGameObject` | Camera |
| `m_Layers` | `InterestLayer` | Layer filter |
| `m_Prefab` | `GameObject` | Item prefab (must have `IndicatorItemUI`) |
| `m_Content` | `RectTransform` | Container |
| `m_HiddenQuests` / `m_HideUntracked` | `bool` | Quest filters |
| `m_KeepInBounds` | `bool` | Keep indicators inside content rect |

Each frame it projects POIs to screen space, clamps within pixel bounds, converts to canvas-local coordinates, applies rotation, and instantiates/updates `IndicatorItemUI`.

### `IndicatorItemUI` (`Components/IndicatorItemUI.cs`)

Single indicator overlay.

| Field | Type | Description |
|---|---|---|
| `m_Text` | `TextReference` | POI name |
| `m_Sprite` | `Image` | POI sprite |
| `m_Color` | `Graphic` | Color tint |
| `m_Opacity` | `CanvasGroup` | Alpha |
| `m_ActiveIfOnscreen` | `GameObject` | Shown when on screen |
| `m_ActiveIfOffscreen` | `GameObject` | Shown when off screen |
| `m_RotateTo` | `RectTransform` | Rotated to point toward POI |

### `MinimapUI` (`Components/MinimapUI.cs`)

Top-down minimap showing POIs as 2D positions relative to the character.

| Field | Type | Description |
|---|---|---|
| `m_Character` | `PropertyGetGameObject` | Character (origin) |
| `m_Camera` | `PropertyGetGameObject` | Camera for orientation |
| `m_Radius` | `PropertyGetDecimal` | World-space radius (default: 10) |
| `m_Layers` | `InterestLayer` | Layer filter |
| `m_Prefab` | `GameObject` | Item prefab (must have `MinimapItemUI`) |
| `m_Content` | `RectTransform` | Container |
| `m_HiddenQuests` / `m_HideUntracked` | `bool` | Quest filters |
| `m_KeepInBounds` | `bool` | Clamp to minimap edge |

### `MinimapItemUI` (`Components/MinimapItemUI.cs`)

Single minimap marker.

| Field | Type | Description |
|---|---|---|
| `m_Text` | `TextReference` | POI name |
| `m_Sprite` | `Image` | POI sprite |
| `m_Color` | `Graphic` | Color tint |
| `m_Opacity` | `CanvasGroup` | Alpha |

---

## Helper Classes (UI Configuration)

### `TFormatUI` (`Classes/TFormatUI.cs`)

Base for state-based graphic formatting. Colors each state:
| State | Default Color |
|---|---|
| Inactive | TextLight |
| Active | TextNormal |
| Completed | Green |
| Abandoned | Yellow |
| Failed | Red |

Also handles selection highlight via `m_GraphicSelected`.

### `FormatQuestUI` (`Classes/FormatQuestUI.cs`)

Extends `TFormatUI` with tracking indicator:
```csharp
Graphic m_GraphicTracking
Color m_ColorIsTracking = Blue
Color m_ColorIsNotTracking = TextNormal
```

### `FormatTaskUI` (`Classes/FormatTaskUI.cs`)

Extends `TFormatUI` — same state colors, no extra fields.

### `TActiveUI` (`Classes/TActiveUI.cs`)

Shows/hides GameObjects per state:
```csharp
GameObject m_ActiveIfInactive
GameObject m_ActiveIfActive
GameObject m_ActiveIfCompleted
GameObject m_ActiveIfAbandoned
GameObject m_ActiveIfFailed
```

### `ActiveQuestUI` (`Classes/ActiveQuestUI.cs`)

Extends `TActiveUI` with:
```csharp
GameObject m_ActiveIfTracking   → shown when quest is tracked
GameObject m_ActiveIfSelected   → shown when quest is the selected one
```
Subscribes to `QuestUI.EventSelect` to track selection.

### `ActiveTaskUI` (`Classes/ActiveTaskUI.cs`)

Extends `TActiveUI` with:
```csharp
GameObject m_ActiveIfIsCounter  → shown when task has a counter and is not inactive
```

### `InteractionQuestUI` (`Classes/InteractionQuestUI.cs`)

Wires UI interactions for quests:
```csharp
Button m_ButtonTrack           → toggles tracking via TQuestUI.ToggleTracking()
Selectable m_SelectQuest       → selects quest via SelectableHelper
```

### `InteractionsTaskUI` (`Classes/InteractionsTaskUI.cs`)

Wires task selection:
```csharp
Selectable m_SelectTask        → selects task via SelectableHelper
```

### `FilterQuests` (`Classes/FilterQuests.cs`)

Quest filtering logic used by `QuestListUI`:
```csharp
StateFlags m_Show              → which states to include (bitmask)
bool m_ShowHidden              → include hidden quests
bool m_HideUntracked           → exclude untracked quests
Filter m_Filter                → None / InLocalList / InGlobalList
LocalListVariables m_LocalList  → local list variable (for InLocalList)
GlobalListVariables m_GlobalList → global list variable (for InGlobalList)
```

### `SelectableHelper` (`Helpers/SelectableHelper.cs`)

Hidden helper component that adds `ISelectHandler` / `IDeselectHandler` callbacks to any Unity `Selectable`. Used by `InteractionQuestUI` and `InteractionsTaskUI`.

```csharp
static void Register(Selectable selectable, Action onSelect, Action onDeselect)
```
