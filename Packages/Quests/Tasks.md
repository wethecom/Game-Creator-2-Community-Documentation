# Tasks — Task System, Journal Entries

**Namespace:** `GameCreator.Runtime.Quests`  
**Assembly:** `GameCreator.Runtime.Quests`

---

## Task Tree

### `Task` (`Classes/Tasks/Task.cs`)

A single node in the quest's task tree. Each `Task` is serialized inside a `TSerializableTree<Task>` (the `TasksTree`).

**Inspector fields:**
| Field | Type | Default | Description |
|---|---|---|---|
| `m_Completion` | `TaskType` | `SubtasksInSequence` | How children determine completion |
| `m_IsHidden` | `bool` | `false` | Hide from UI unless `ShowHidden` is on |
| `m_Name` | `PropertyGetString` | — | Task title (dynamic) |
| `m_Description` | `PropertyGetString` | — | Task description (dynamic) |
| `m_Color` | `PropertyGetColor` | White | Display color |
| `m_Sprite` | `PropertyGetSprite` | None | Display sprite |
| `m_UseCounter` | `ProgressType` | `None` | Counter mode |
| `m_CountTo` | `PropertyGetDecimal` | `3` | Max counter value (when `UseCounter ≠ None`) |
| `m_ValueFrom` | `PropertyGetDecimal` | `GetDecimalGlobalName` | Property source when `UseCounter == Property` |
| `m_CheckWhen` | `RunEvent` | `EventOnLateUpdate` | Event that triggers value polling for Property mode |
| `m_OnActivate` | `RunInstructionsList` | — | Instructions on task activate |
| `m_OnDeactivate` | `RunInstructionsList` | — | Instructions on task deactivate |
| `m_OnComplete` | `RunInstructionsList` | — | Instructions on task complete |
| `m_OnAbandon` | `RunInstructionsList` | — | Instructions on task abandon |
| `m_OnFail` | `RunInstructionsList` | — | Instructions on task fail |

**Properties:**
```csharp
TaskType Completion        → SubtasksInSequence / SubtasksInCombination / AnySubtask / Manual
bool IsHidden              → whether hidden from UI
ProgressType UseCounter    → None / Value / Property
PropertyGetDecimal ValueFrom  → the property source for Property mode
```

**Getters:**
```csharp
string GetName(Args args)
string GetDescription(Args args)
Color GetColor(Args args)
Sprite GetSprite(Args args)
double GetCountTo(Args args)    → returns 0 for None, the count value for Value/Property
```

**Runtime lifecycle:**
```csharp
Task RunOnActivate(Args args)
Task RunOnDeactivate(Args args)
Task RunOnComplete(Args args)
Task RunOnAbandon(Args args)
Task RunOnFail(Args args)
Trigger CreateCheckWhen(InstructionList instructions)   → creates a Trigger for Property mode
```

### `TasksTree` (`Classes/Tasks/TasksTree.cs`)

Inherits `TSerializableTree<Task>` — a tree data structure where each node is a `Task` and children represent subtasks. Key constants:
- `NODE_INVALID` = -1 (used for absent parent/child)

Tree operations used by the system:
```csharp
int FirstRootId              → first root node ID
int[] RootIds                → all root node IDs
int Parent(int taskId)       → parent of a node
List<int> Children(int taskId)  → children of a node
List<int> Siblings(int taskId)  → siblings of a node (including self)
Task Get(int taskId)         → get task by ID
bool Contains(int taskId)    → check if ID exists
```

### `TaskUtils` (`Classes/Tasks/TaskUtils.cs`)

Internal static utility that implements the logic for each `TaskType`:

**`CanComplete` / `CanAbandon` / `CanFail` rules:**
- All modes require the task itself to be Active.
- All modes require the parent to be Active (or be root).
- `SubtasksInSequence`: all previous siblings must be completed.
- `SubtasksInCombination`: no sibling ordering constraint.
- `AnySubtask`: no other sibling may be completed.
- `Manual`: always allowed if active.

**`OnCompleteFrom{Mode}` propagation:**
- **Sequence:** after completing a child, activate the next uncompleted sibling; if all siblings done, complete the parent.
- **Combination:** after completing a child, if all children are done, complete the parent.
- **AnySubtask:** after completing any child, immediately complete the parent.
- **Manual:** no automatic propagation.

**`OnAbandonFrom{Mode}` / `OnFailFrom{Mode}` propagation:**
- **Sequence / Combination / Manual:** abandon/fail the parent.
- **AnySubtask:** if no children remain active, abandon/fail the parent.

---

## Journal Entries

### `QuestEntry` (`Classes/Journal/Entries/QuestEntry.cs`)

A struct storing per-quest runtime state:
```csharp
State State          → current quest state
bool IsTracking      → whether the quest is being tracked
```

Factory methods: `NewActive(bool)`, `NewInactive(bool)`, `NewCompleted(bool)`, `NewAbandoned(bool)`, `NewFailed(bool)`.

### `QuestEntries` (`Classes/Journal/Entries/QuestEntries.cs`)

A `TSerializableDictionary<IdString, QuestEntry>`. Keyed by the quest's `UniqueID` hash.

```csharp
State GetState(IdString questId)
bool IsActive(IdString questId)
bool IsInactive(IdString questId)
bool IsCompleted(IdString questId)
bool IsAbandoned(IdString questId)
bool IsFailed(IdString questId)
bool IsTracking(IdString questId)
```

### `TaskEntry` (`Classes/Journal/Entries/TaskEntry.cs`)

A struct storing per-task runtime state:
```csharp
State State          → current task state
double Value         → counter value (when UseCounter ≠ None)
```

Factory methods: `NewActive(double)`, `NewInactive(double)`, `NewCompleted(double)`, `NewAbandoned(double)`, `NewFailed(double)`.

### `TaskEntries` (`Classes/Journal/Entries/TaskEntries.cs`)

A `TSerializableDictionary<TaskKey, TaskEntry>`. Keyed by quest hash + task ID.

```csharp
State GetState(Quest quest, int taskId)
bool IsActive(Quest quest, int taskId)
bool IsInactive(Quest quest, int taskId)
bool IsCompleted(Quest quest, int taskId)
bool IsAbandoned(Quest quest, int taskId)
bool IsFailed(Quest quest, int taskId)
```

### `TaskKey` (`Classes/Journal/Entries/TaskKey.cs`)

A struct used as dictionary key:
```csharp
int TaskId           → the task ID within the quest
TaskKey(Quest quest, int taskId)
TaskKey(int questHash, int taskId)
```
Equality is based on `(questHash, taskId)` pair.

---

## Internal Journal Containers

### `Quests` (`Classes/Journal/Quests.cs`)

Internal class (non-serialized `Journal` reference). Manages the `QuestEntries` dictionary and fires `EventTrack` / `EventUntrack` when tracking changes.

Methods mirror `Journal`'s public API but operate directly on the entries dictionary and execute the quest's `RunOn*` instructions:
```csharp
Task<bool> Activate(Quest quest)
Task<bool> Deactivate(Quest quest)
Task<bool> Complete(Quest quest)
Task<bool> Abandon(Quest quest)
Task<bool> Fail(Quest quest)
bool Track(Quest quest)
bool Untrack(Quest quest)
```

### `Tasks` (`Classes/Journal/Tasks.cs`)

Internal class managing `TaskEntries`. Contains the core task state-machine logic. When a task transitions, it evaluates the parent task type and calls the appropriate `TaskUtils.On*From{Mode}` method. After any task state change, `EvaluateQuestOnChangeTask` checks all root tasks to determine if the quest itself should transition.

```csharp
Task<bool> Activate(Quest quest, int taskId)     // activates children per TaskType
Task<bool> Deactivate(Quest quest, int taskId)
Task<bool> Complete(Quest quest, int taskId)
Task<bool> Abandon(Quest quest, int taskId)
Task<bool> Fail(Quest quest, int taskId)
double GetValue(Quest quest, int taskId)
bool SetValue(Quest quest, int taskId, double value)
```

Events: `EventActivate`, `EventDeactivate`, `EventComplete`, `EventAbandon`, `EventFail`, `EventValueChange`.

---

## Helpers

### `PickTask` (`Classes/Helpers/PickTask.cs`)

Serializable pair `(Quest, taskId)` used throughout the system to reference a specific task.

```csharp
Quest Quest         → the quest asset
int TaskId          → task ID (NODE_INVALID if invalid)
bool IsValid        → quest != null && quest.Contains(taskId)
bool Is(Quest quest, int taskId)
bool IsNot(Quest quest, int taskId)
```

### `CompareQuestOrAny` (`Classes/Helpers/CompareQuestOrAny.cs`)

Used in VisualScripting events to optionally filter by a specific quest or accept any quest.

```csharp
bool Any            → if true, matches any quest
bool Match(Quest compareTo, Args args)
bool Match(Quest compareTo, GameObject args)
Quest Get(Args args)
Quest Get(GameObject target)
```
