# Properties — Property Get/Set Types

**Namespace:** `GameCreator.Runtime.Quests`  
**Assembly:** `GameCreator.Runtime.Quests`

Property types allow referencing Quest assets from VisualScripting, the UI system, and other property fields.

---

## Field Wrappers

### `PropertyGetQuest` (`Properties/Fields/Get/PropertyGetQuest.cs`)

Generic property getter for `Quest`. Default type is `GetQuestInstance`.
```csharp
class PropertyGetQuest : TPropertyGet<PropertyTypeGetQuest, Quest>
```

### `PropertySetQuest` (`Properties/Fields/Set/PropertySetQuest.cs`)

Generic property setter for `Quest`. Default type is `SetQuestNone`.
```csharp
class PropertySetQuest : TPropertySet<PropertyTypeSetQuest, Quest>
```

---

## Get Base Type

### `PropertyTypeGetQuest` (`Properties/Types/Get/Base/PropertyTypeGetQuest.cs`)

```csharp
abstract class PropertyTypeGetQuest : TPropertyTypeGet<Quest>
```

---

## Get Types — Quest Reference

| Class | Title | Category | Description |
|---|---|---|---|
| `GetQuestInstance` | Quest | Quest | Direct reference to a Quest asset |
| `GetQuestGlobalList` | Global List Variable | Variables/Global List Variable | Quest from a Global List Variable |
| `GetQuestGlobalName` | Global Name Variable | Variables/Global Name Variable | Quest from a Global Name Variable |
| `GetQuestLocalList` | Local List Variable | Variables/Local List Variable | Quest from a Local List Variable |
| `GetQuestLocalName` | Local Name Variable | Variables/Local Name Variable | Quest from a Local Name Variable |
| `GetQuestUILastSelected` | Last Quest Selected | UI/Last Quest Selected | The quest last selected in any `QuestUI` |
| `GetQuestLastActivated` | Last Quest Activated | States/Last Quest Activated | `Quest.LastQuestActivated` |
| `GetQuestLastDeactivated` | Last Quest Deactivated | States/Last Quest Deactivated | `Quest.LastQuestDeactivated` |
| `GetQuestLastCompleted` | Last Quest Completed | States/Last Quest Completed | `Quest.LastQuestCompleted` |
| `GetQuestLastAbandoned` | Last Quest Abandoned | States/Last Quest Abandoned | `Quest.LastQuestAbandoned` |
| `GetQuestLastFailed` | Last Quest Failed | States/Last Quest Failed | `Quest.LastQuestFailed` |

**Utility factory methods:**
```csharp
GetQuestInstance.Create(Quest quest = null) → PropertyGetQuest
GetQuestUILastSelected.Create()             → PropertyGetQuest
GetQuestLastActivated.Create()              → PropertyGetQuest
// ... same pattern for all "Last" types
```

---

## Get Types — Other Types

### GameObject

| Class | Title | Category | Description |
|---|---|---|---|
| `GetGameObjectQuestsJournal` | Journal | Quests/Journal | Returns the GameObject of a referenced Journal component |

### Decimal

| Class | Title | Category | Description |
|---|---|---|---|
| `GetDecimalTaskValue` | Task Value from Journal | Quests/Task Value from Journal | Current counter value of a task |
| `GetDecimalTaskMaxValue` | Task Max Value | Quests/Task Max Value | Max counter value of a task |

### String

| Class | Title | Category | Description |
|---|---|---|---|
| `GetStringQuestName` | Quest Name | Quests/Quest Name | Quest title via `quest.GetTitle(args)` |
| `GetStringQuestDescription` | Quest Description | Quests/Quest Description | Quest description via `quest.GetDescription(args)` |
| `GetStringTaskName` | Task Name | Quests/Task Name | Task name via `task.GetName(args)` |
| `GetStringTaskDescription` | Task Description | Quests/Task Description | Task description via `task.GetDescription(args)` |

### Color

| Class | Title | Category | Description |
|---|---|---|---|
| `GetQuestQuestColor` | Quest Color | Quests/Quest Color | Quest color via `quest.GetColor(args)` |
| `GetQuestTaskColor` | Task Color | Quests/Task Color | Task color via `task.GetColor(args)` |

### Sprite

| Class | Title | Category | Description |
|---|---|---|---|
| `GetQuestQuestSprite` | Quest Sprite | Quests/Quest Sprite | Quest sprite via `quest.GetSprite(args)` |
| `GetQuestTaskSprite` | Task Sprite | Quests/Task Sprite | Task sprite via `task.GetSprite(args)` |

---

## Set Base Type

### `PropertyTypeSetQuest` (`Properties/Types/Set/Base/PropertyTypeSetQuest.cs`)

```csharp
abstract class PropertyTypeSetQuest : TPropertySet<Quest>
```

---

## Set Types

| Class | Title | Category | Description |
|---|---|---|---|
| `SetQuestNone` | None | None | No-op setter |
| `SetQuestGlobalList` | Global List Variable | Global List Variable | Sets a Quest in a Global List Variable |
| `SetQuestGlobalName` | Global Name Variable | Global Name Variable | Sets a Quest in a Global Name Variable |
| `SetQuestLocalList` | Local List Variable | Local List Variable | Sets a Quest in a Local List Variable |
| `SetQuestLocalName` | Local Name Variable | Local Name Variable | Sets a Quest in a Local Name Variable |

All variable-based set types use `ValueQuest.TYPE_ID` ("quest") and support both `Set(value, args)` and `Get(args)` operations.
