# VisualScripting — VS Integrations

**Namespace:** `GameCreator.Runtime.Quests`  
**Assembly:** `GameCreator.Runtime.Quests`

---

## Conditions

All condition nodes under `Quests/` category.

### Quest State Checks

| Class | Title | Category | Description |
|---|---|---|---|
| `ConditionQuestsIsQuestActive` | Is Quest Active | Quests/Is Quest Active | True if quest is Active |
| `ConditionQuestsIsQuestInactive` | Is Quest Inactive | Quests/Is Quest Inactive | True if quest is Inactive |
| `ConditionQuestsIsQuestCompleted` | Is Quest Completed | Quests/Is Quest Completed | True if quest is Completed |
| `ConditionQuestsIsQuestAbandoned` | Is Quest Abandoned | Quests/Is Quest Abandoned | True if quest is Abandoned |
| `ConditionQuestsIsQuestFailed` | Is Quest Failed | Quests/Is Quest Failed | True if quest is Failed |

All accept `Journal` (PropertyGetGameObject) and `Quest` (PropertyGetQuest) parameters.

### Task State Checks

| Class | Title | Category | Description |
|---|---|---|---|
| `ConditionQuestsIsTaskActive` | Is Task Active | Quests/Is Task Active | True if task is Active |
| `ConditionQuestsIsTaskInactive` | Is Task Inactive | Quests/Is Task Inactive | True if task is Inactive |
| `ConditionQuestsIsTaskCompleted` | Is Task Completed | Quests/Is Task Completed | True if task is Completed |
| `ConditionQuestsIsTaskAbandoned` | Is Task Abandoned | Quests/Is Task Abandoned | True if task is Abandoned |
| `ConditionQuestsIsTaskFailed` | Is Task Failed | Quests/Is Task Failed | True if task is Failed |

All accept `Journal` and `PickTask` parameters.

### Comparison

| Class | Title | Category | Description |
|---|---|---|---|
| `ConditionQuestsCompareSame` | Are Quests Equal | Quests/Are Quests Equal | True if two Quest references point to the same asset |

### Group Checks

| Class | Title | Category | Description |
|---|---|---|---|
| `ConditionQuestsGroupAllCompleted` | Are all Quests Completed | Quests/Groups/Are all Quests Completed | True if every quest in a `CollectorListVariable` is completed |
| `ConditionQuestsGroupAnyCompleted` | Is any Quest Completed | Quests/Groups/Is any Quest Completed | True if at least one quest in a list is completed |

---

## Events

All events subscribe to Journal events in `OnStart`/`OnEnable` and unsubscribe in `OnDisable`.

### Base Classes

| Class | Description |
|---|---|
| `TEventOnQuest` | Base for quest events. Accepts `Journal` (PropertyGetGameObject) and `CompareQuestOrAny` (filter by specific quest or any). Calls `OnChange(Quest)` when matched. |
| `TEventOnTask` | Base for task events. Accepts `Journal` and `PickTask`. Calls `OnChange(Quest, int taskId)` when matched. |

### Quest Events

| Class | Title | Category | Fires when… |
|---|---|---|---|
| `EventOnQuestActivate` | On Quest Activate | Quests/On Quest Activate | A quest is activated |
| `EventOnQuestDeactivate` | On Quest Deactivate | Quests/On Quest Deactivate | A quest is deactivated |
| `EventOnQuestComplete` | On Quest Complete | Quests/On Quest Complete | A quest is completed |
| `EventOnQuestAbandon` | On Quest Abandon | Quests/On Quest Abandon | A quest is abandoned |
| `EventOnQuestFail` | On Quest Fail | Quests/On Quest Fail | A quest is failed |
| `EventOnAnyQuestTrack` | On Any Quest Track | Quests/On Any Quest Track | A quest starts being tracked |
| `EventOnAnyQuestUntrack` | On Any Quest Untrack | Quests/On Any Quest Untrack | A quest stops being tracked |

### Task Events

| Class | Title | Category | Fires when… |
|---|---|---|---|
| `EventOnTaskActivate` | On Task Activate | Quests/On Task Activate | A task is activated |
| `EventOnTaskDeactivate` | On Task Deactivate | Quests/On Task Deactivate | A task is deactivated |
| `EventOnTaskComplete` | On Task Complete | Quests/On Task Complete | A task is completed |
| `EventOnTaskAbandon` | On Task Abandon | Quests/On Task Abandon | A task is abandoned |
| `EventOnTaskFail` | On Task Fail | Quests/On Task Fail | A task is failed |
| `EventOnTaskValueChange` | On Task Value Change | Quests/On Task Value Change | A task's counter value changes |

---

## Instructions

All instructions under `Quests/` category.

### Quest State Instructions

| Class | Title | Category | Description |
|---|---|---|---|
| `InstructionQuestsActivate` | Quest Activate | Quests/Quest Activate | Activates a quest |
| `InstructionQuestsDeactivate` | Quest Deactivate | Quests/Quest Deactivate | Deactivates a quest |
| `InstructionQuestsSetQuest` | Set Quest | Quests/Set Quest | Sets a Quest value (setter property → getter property) |

All accept `Journal` (PropertyGetGameObject) and `Quest` (PropertyGetQuest). `Activate`/`Deactivate` have `m_WaitToComplete` toggle.

### Task State Instructions

| Class | Title | Category | Description |
|---|---|---|---|
| `InstructionQuestsTaskComplete` | Task Complete | Quests/Task Complete | Completes a task |
| `InstructionQuestsTaskAbandon` | Task Abandon | Quests/Task Abandon | Abandons a task |
| `InstructionQuestsTaskFail` | Task Fail | Quests/Task Fail | Fails a task |

All accept `Journal` and `PickTask`. All have `m_WaitToComplete` toggle.

### Task Value Instruction

| Class | Title | Category | Description |
|---|---|---|---|
| `InstructionQuestTaskValue` | Task Value | Quests/Task Value | Sets, adds, or subtracts a task's counter value (uses `ChangeDecimal`) |

Accepts `Journal`, `PickTask`, and `ChangeDecimal`. Gets the current value, applies the change, then calls `journal.SetTaskValue()`. Auto-completes the task if value reaches the max.

### Tracking Instructions

| Class | Title | Category | Description |
|---|---|---|---|
| `InstructionQuestTrack` | Quest Track | Quests/Quest Track | Starts tracking a quest |
| `InstructionQuestUntrack` | Quest Untrack | Quests/Quest Untrack | Stops tracking a quest |
| `InstructionQuestUntrackAll` | Quest Untrack All | Quests/Quest Untrack All | Untracks all tracked quests |

---

## Spots (Points of Interest)

Spots attach to `Hotspot` components to register points of interest for the compass, minimap, and indicator systems.

### Base

| Class | Description |
|---|---|
| `TSpotPoi` | Abstract `Spot` base. Provides offset/space, layer filter, fade distances, `Position` calculation, `Alpha` fading, and registration with `PointsOfInterest` static registry. |

**Properties:**
```csharp
Vector3 Position              → world position with offset
InterestLayer Layers           → which layers this POI belongs to
float Alpha                   → current fade alpha (0–1)
abstract string GetName       → display name
abstract Sprite GetSprite     → display sprite
abstract Color GetColor       → display color
abstract bool Filter(bool hiddenQuests, bool hideUntracked)  → quest visibility filter
```

**Registration:** On hotspot activate, calls `PointsOfInterest.Insert(id, this)`. On deactivate or disable, calls `PointsOfInterest.Remove(id)`.

### Concrete Spots

| Class | Title | Category | Description |
|---|---|---|---|
| `SpotQuestsCustomPoi` | Point of Interest | Quests/Point of Interest | Generic POI with custom Name/Sprite/Color properties. Always visible. |
| `SpotQuestsTaskPoi` | Task of Interest | Quests/Task of Interest | POI that follows a specific task. Only visible when the task is active. Name/sprite/color come from the task. Listens to `EventTaskActivate/Complete/Abandon/Fail/Deactivate`. |

### Registry

| Class | Description |
|---|---|
| `PointsOfInterest` (`Classes/Interests/PointsOfInterest.cs`, in `GameCreator.Runtime.Common`) | Static `Dictionary<int, TSpotPoi>` registry. Cleared on scene load (single mode). Provides `Insert(int key, TSpotPoi)`, `Remove(int key)`, and `List` property. |
