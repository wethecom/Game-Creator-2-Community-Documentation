# Quests Package — Overview

**Namespace:** `GameCreator.Runtime.Quests`  
**Assembly:** `GameCreator.Runtime.Quests`  
**Source root:** `Packages/Quests/Runtime/`

The Quests package provides a full quest-log system: quest definitions (ScriptableObject), a runtime Journal component that tracks per-quest/task state, task trees with four completion modes, quest tracking, and save/restore via Memories.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     QuestsRepository                         │
│              (Settings singleton, holds QuestsList)          │
└──────────┬──────────────────────────────────────────────────┘
           │ QuestsList maintains lookup from IdString → Quest
           │ and from taskId → Quest (reverse lookup)
           ▼
┌─────────────────────────────────────────────────────────────┐
│                       Journal (MonoBehaviour)                 │
│  ┌───────────────────┐   ┌───────────────────────────────┐   │
│  │  m_Quests (Quests) │   │  m_Tasks (Tasks)              │   │
│  │  └─QuestEntries    │   │  └─TaskEntries                │   │
│  │    IdString→QuestEntry│ │    TaskKey→TaskEntry         │   │
│  └───────────────────┘   └───────────────────────────────┘   │
│  Events: EventQuestActivate, EventQuestComplete, …           │
│          EventTaskActivate, EventTaskValueChange, …          │
└─────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Quest (ScriptableObject)                     │
│  ┌───────────────────────────────────────────────┐           │
│  │  TasksTree (TSerializableTree<Task>)           │           │
│  │  ┌──── Task (root)                            │           │
│  │  │    ├── Task (child, SubtasksInSequence)     │           │
│  │  │    ├── Task (child, SubtasksInCombination)  │           │
│  │  │    └── Task (child, Manual)                 │           │
│  │  └─────────────────────────────────────────────│           │
│  │  RunInstructions: OnActivate, OnDeactivate,    │           │
│  │    OnComplete, OnAbandon, OnFail               │           │
│  └───────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

---

## Quest / Task State Machine

```
                      ┌──────────┐
         Activate     │          │     Deactivate
      ┌──────────────▶│  Active  │◀─────────────────┐
      │               │          │                   │
      │               └────┬─────┘                   │
      │                    │                         │
      │          ┌─────────┼──────────────┐          │
      │          ▼         ▼              ▼          │
      │   ┌──────────┐ ┌──────────┐ ┌──────────┐    │
      │   │Completed │ │Abandoned │ │  Failed  │    │
      │   │          │ │          │ │          │    │
      │   └──────────┘ └──────────┘ └──────────┘    │
      │                                             │
      └─────────────────────────────────────────────┘
                      Inactive
```

- **Inactive** — default; quest/task not yet started.
- **Active** — quest/task is running.
- **Completed** — finished successfully (terminal).
- **Abandoned** — given up (terminal).
- **Failed** — failed (terminal).

Once a quest/task is in a finished state (Completed, Abandoned, Failed) it cannot transition to any other state.

---

## Components

### `Journal` (`Components/Journal.cs`)

The central runtime component. Add to any GameObject (typically the player).

**Inspector fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_TrackMode` | `TrackMode` | `SingleQuest` | Whether only one or multiple quests can be tracked at once |
| `m_Quests` | `Quests` | — | Internal quest-state container |
| `m_Tasks` | `Tasks` | — | Internal task-state container |

**Properties:**
| Property | Type | Description |
|---|---|---|
| `TrackMode` | `TrackMode` | Current tracking mode |
| `QuestEntries` | `QuestEntries` | Dictionary of quest ID → `QuestEntry` |
| `TaskEntries` | `TaskEntries` | Dictionary of `TaskKey` → `TaskEntry` |
| `Args` | `Args` | Runtime arguments (self = journal GameObject) |

**Quest events:**
| Event | Signature | Fires when… |
|---|---|---|
| `EventQuestChange` | `Action<Quest>` | Any quest state changes |
| `EventQuestActivate` | `Action<Quest>` | A quest is activated |
| `EventQuestDeactivate` | `Action<Quest>` | A quest is deactivated |
| `EventQuestComplete` | `Action<Quest>` | A quest becomes completed |
| `EventQuestAbandon` | `Action<Quest>` | A quest becomes abandoned |
| `EventQuestFail` | `Action<Quest>` | A quest becomes failed |
| `EventQuestTrack` | `Action<Quest>` | A quest starts tracking |
| `EventQuestUntrack` | `Action<Quest>` | A quest stops tracking |

**Task events:**
| Event | Signature | Fires when… |
|---|---|---|
| `EventTaskChange` | `Action<Quest>` | Any task within a quest changes |
| `EventTaskActivate` | `Action<Quest, int>` | A task is activated |
| `EventTaskDeactivate` | `Action<Quest, int>` | A task is deactivated |
| `EventTaskComplete` | `Action<Quest, int>` | A task is completed |
| `EventTaskAbandon` | `Action<Quest, int>` | A task is abandoned |
| `EventTaskFail` | `Action<Quest, int>` | A task is failed |
| `EventTaskValueChange` | `Action<Quest, int>` | A task's counter value changes |

**Quest queries:**
```csharp
State GetQuestState(Quest quest)
bool IsQuestActive(Quest quest)
bool IsQuestInactive(Quest quest)
bool IsQuestCompleted(Quest quest)
bool IsQuestAbandoned(Quest quest)
bool IsQuestFailed(Quest quest)
bool IsQuestTracking(Quest quest)
```

**Task queries:**
```csharp
State GetTaskState(Quest quest, int taskId)
bool IsTaskActive(Quest quest, int taskId)
bool IsTaskInactive(Quest quest, int taskId)
bool IsTaskCompleted(Quest quest, int taskId)
bool IsTaskAbandoned(Quest quest, int taskId)
bool IsTaskFailed(Quest quest, int taskId)
double GetTaskValue(Quest quest, int taskId)
```

**Quest mutators:**
```csharp
Task<bool> ActivateQuest(Quest quest)          // activates quest + first root task
Task<bool> DeactivateQuest(Quest quest)        // deactivates quest + all root tasks
bool TrackQuest(Quest quest)                   // add to tracked (must be active)
bool UntrackQuest(Quest quest)                 // remove from tracked
void UntrackQuests()                           // untrack all currently tracked
```

**Task mutators:**
```csharp
Task<bool> ActivateTask(Quest quest, int taskId)
Task<bool> DeactivateTask(Quest quest, int taskId)
Task<bool> CompleteTask(Quest quest, int taskId)
Task<bool> AbandonTask(Quest quest, int taskId)
Task<bool> FailTask(Quest quest, int taskId)
Task<bool> SetTaskValue(Quest quest, int taskId, double value)  // auto-completes at max
```

All mutators return `false` if the transition is invalid (e.g. completing an inactive task). Completing/abandoning/failing the last root task automatically transitions the parent quest.

---

## ScriptableObjects

### `Quest` (`ScriptableObjects/Quest.cs`)

**Asset Menu:** `Game Creator/Quests/Quest`

**Inspector fields:**
| Field | Type | Description |
|---|---|---|
| `m_Title` | `PropertyGetString` | Quest title (dynamic) |
| `m_Description` | `PropertyGetString` | Quest description (dynamic) |
| `m_Color` | `PropertyGetColor` | Display color |
| `m_Sprite` | `PropertyGetSprite` | Display sprite |
| `m_Type` | `QuestType` | `Normal` or `Hidden` |
| `m_SortOrder` | `int` | Sorting priority in UI |
| `m_UniqueId` | `UniqueID` | Runtime ID (`IdString`) |
| `m_Tasks` | `TasksTree` | Task tree (see Tasks.md) |
| `m_OnActivate` | `RunInstructionsList` | Instructions run on activate |
| `m_OnDeactivate` | `RunInstructionsList` | Instructions run on deactivate |
| `m_OnComplete` | `RunInstructionsList` | Instructions run on complete |
| `m_OnAbandon` | `RunInstructionsList` | Instructions run on abandon |
| `m_OnFail` | `RunInstructionsList` | Instructions run on fail |

**Properties:**
```csharp
IdString Id                        → the UniqueID hash
QuestType Type                     → Normal / Hidden
int SortOrder                      → sorting order
TasksTree Tasks                    → the task tree
```

**Getters (dynamic values):**
```csharp
string GetTitle(Args args)
string GetDescription(Args args)
Color GetColor(Args args)
Sprite GetSprite(Args args)
Task GetTask(int taskId)
bool Contains(int taskId)
```

**Runtime Lifecycle events (static):**
```csharp
static Quest LastQuestActivated
static Quest LastQuestDeactivated
static Quest LastQuestCompleted
static Quest LastQuestAbandoned
static Quest LastQuestFailed
```

**Instruction runners:**
```csharp
Task RunOnActivate(Args args)
Task RunOnDeactivate(Args args)
Task RunOnComplete(Args args)
Task RunOnAbandon(Args args)
Task RunOnFail(Args args)
```

---

## Enums

### `State` / `StateFlags` (`Classes/Enums/State.cs`)

```csharp
enum State { Inactive = 0, Active = 1, Completed = 2, Abandoned = 3, Failed = 4 }

[Flags] enum StateFlags
{
    Inactive  = 1 << 0,  // 0b00001
    Active    = 1 << 1,  // 0b00010
    Completed = 1 << 2,  // 0b00100
    Abandoned = 1 << 3,  // 0b01000
    Failed    = 1 << 4,  // 0b10000
}
```

Extensions: `IsActive()`, `IsInactive()`, `IsCompleted()`, `IsAbandoned()`, `IsFailed()`, `IsFinished()` (completed/abandoned/failed).

### `QuestType` (`Classes/Enums/QuestType.cs`)

```csharp
enum QuestType { Normal, Hidden }
```
`Hidden` quests are excluded from UI lists unless `ShowHidden` is toggled.

### `TaskType` (`Classes/Enums/TaskType.cs`)

```csharp
enum TaskType
{
    SubtasksInSequence,      // children complete left-to-right
    SubtasksInCombination,   // all children must complete
    AnySubtask,              // any single child completes the parent
    Manual,                  // parent completes manually; no child auto-propagation
}
```

### `ProgressType` (`Classes/Enums/ProgressType.cs`)

```csharp
enum ProgressType { None = 0, Value = 1, Property = 2 }
```
Controls whether a task uses a counter.

### `TrackMode` (`Classes/Enums/TrackMode.cs`)

```csharp
enum TrackMode { SingleQuest, MultipleQuests }
```

### `InterestLayer` (`Classes/Enums/InterestLayer.cs`)

```csharp
[Flags] enum InterestLayer
{
    Layer1 = 0b00001,
    Layer2 = 0b00010,
    Layer3 = 0b00100,
    Layer4 = 0b01000,
    Layer5 = 0b10000,
}
static class InterestLayers { const Every = 0b11111; const None = 0; }
```

---

## Settings / Repository

### `QuestsRepository` (`Settings/QuestsRepository.cs`)

Repository ID: `"quests.general"`. Singleton accessible via `Settings.From<QuestsRepository>()`.

**Properties:**
```csharp
QuestsList Quests    → the master quest registry
```

### `QuestsSettings` (`Settings/QuestsSettings.cs`)

Asset repository wrapper. In the Editor, it scans for all `Quest` assets via `AssetDatabase.FindAssets` and populates the `QuestsList`.

### `QuestsList` (`Settings/Classes/QuestsList.cs`)

Maintains a serialized `Quest[]` array and builds non-serialized lookup dictionaries.

```csharp
Quest[] Quests                             → all registered quests
Quest Get(IdString questId)                → lookup by ID
Quest GetFromTaskId(int taskId)            → reverse lookup: task → owning quest
```

---

## Memories / Save System

### `MemoryJournal` (`Memories/MemoryJournal.cs`)

A `Memory` component. When saving, captures a `TokenJournal` from the Journal. When loading, restores quest/task entries.

### `TokenJournal` (`Memories/Tokens/TokenJournal.cs`)

Serializes `QuestEntries` and `TaskEntries`. The static `OnRemember` method clears and repopulates the Journal's entries, then calls `journal.OnRemember()` to re-bind property-driven task value tracking.

---

## Variables

### `ValueQuest` (`Variables/ValueQuest.cs`)

A `TValue` type for the GameCreator variable system. Type ID: `"quest"`. Allows storing `Quest` references in Local/Global Name and List variables.

---

## Icons

| Class | Asset | Purpose |
|---|---|---|
| `IconJournalOutline` | `Icons/` | Outline journal icon |
| `IconJournalSolid` | `Icons/` | Solid journal icon |
| `IconPointInterest` | `Icons/` | Point of interest icon |
| `IconQuestOutline` | `Icons/` | Outline quest icon |
| `IconQuestSolid` | `Icons/` | Solid quest icon |
| `IconSubtaskCombination` | `Icons/` | Combination subtask icon |
| `IconSubtaskManual` | `Icons/` | Manual subtask icon |
| `IconSubtaskSequence` | `Icons/` | Sequence subtask icon |
| `IconSubtaskSingle` | `Icons/` | Single (Any) subtask icon |
| `IconTaskOutline` | `Icons/` | Outline task icon |
| `IconTaskSolid` | `Icons/` | Solid task icon |
