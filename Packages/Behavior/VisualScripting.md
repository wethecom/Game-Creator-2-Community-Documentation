# Visual Scripting Integrations

**Namespace:** `GameCreator.Runtime.Behavior`  
**Source:** `VisualScripting/`

---

## 1. Events

### 1.1 `EventProcessorStart` — `Events/EventProcessorStart.cs`

| Attribute | Value |
|---|---|
| `Title` | On Processor Start |
| `Category` | `Behavior/On Processor Start` |
| `Image` | `IconProcessor` (Green) |
| `Keywords` | AI, Behavior Tree, State Machine, Utility, Need, Goal, Plan, GOAP |

```csharp
public class EventProcessorStart : VisualScripting.Event
```

Subscribes to `Processor.EventStart` — fired when the graph's status transitions from non-Running to Running (i.e. a new execution cycle begins).

**Parameters:**
- `PropertyGetGameObject m_Processor` — reference to the target `Processor`.

### 1.2 `EventProcessorFinish` — `Events/EventProcessorFinish.cs`

| Attribute | Value |
|---|---|
| `Title` | On Processor Finish |
| `Category` | `Behavior/On Processor Finish` |
| `Image` | `IconProcessor` (Red) |
| `Keywords` | AI, Behavior Tree, State Machine, Utility, Need, Goal, Plan, GOAP |

```csharp
public class EventProcessorFinish : VisualScripting.Event
```

Subscribes to `Processor.EventFinish` — fired when the graph's status transitions from Running to non-Running (Success or Failure).

**Parameters:**
- `PropertyGetGameObject m_Processor` — reference to the target `Processor`.

---

## 2. Conditions

### 2.1 `ConditionProcessorIsRunning` — `Conditions/ConditionProcessorIsRunning.cs`

| Attribute | Value |
|---|---|
| `Title` | Is Processor Running |
| `Category` | `Behavior/Is Processor Running` |
| `Image` | `IconProcessor` (Blue) |
| `Keywords` | AI, Behavior Tree, State Machine, Utility, Need, Goal, Plan, GOAP |

```csharp
public class ConditionProcessorIsRunning : Condition
```

| Property | Description |
|---|---|
| `Summary` | `"{m_Processor} is Running"` |

Returns `true` when `processor.Status == Status.Running`.

**Parameters:**
- `PropertyGetGameObject m_Processor` — reference to the target `Processor`.

---

## 3. Instructions

### 3.1 `InstructionProcessorUpdate` — `Instructions/InstructionProcessorUpdate.cs`

| Attribute | Value |
|---|---|
| `Title` | Processor Update |
| `Category` | `Behavior/Processor Update` |
| `Image` | `IconProcessor` (Blue) |
| `Keywords` | AI, Behavior Tree, State Machine, Utility, Need, Goal, Plan, GOAP |

```csharp
public class InstructionProcessorUpdate : Instruction
```

Calls `processor.Tick()` to perform a single manual update. Only effective when the Processor's `UpdateTime` is set to `Manual`.

**Parameters:**
- `PropertyGetGameObject m_Processor` — reference to the target `Processor`.

### 3.2 `InstructionActionPlanAddGoal` — `Instructions/InstructionActionPlanAddGoal.cs`

| Attribute | Value |
|---|---|
| `Title` | Add Goal |
| `Category` | `Behavior/Action Plan/Add Goal` |
| `Image` | `IconActionPlanOutline` (Green) + `OverlayPlus` |
| `Keywords` | AI, Action, Goal, Plan, GOAP |

```csharp
public class InstructionActionPlanAddGoal : Instruction
```

Creates a `Goal(name, weight)` and calls `m_ActionPlan.AddGoal(goal, processor)`.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `Processor` | `PropertyGetGameObject` | Target Processor |
| `Action Plan` | `ActionPlan` (direct reference) | Target Action Plan asset |
| `Name` | `IdString` | Goal name identifier |
| `Weight` | `PropertyGetDecimal` | Goal weight for plan scoring |

### 3.3 `InstructionActionPlanRemoveGoal` — `Instructions/InstructionActionPlanRemoveGoal.cs`

| Attribute | Value |
|---|---|
| `Title` | Remove Goal |
| `Category` | `Behavior/Action Plan/Remove Goal` |
| `Image` | `IconActionPlanOutline` (Red) + `OverlayMinus` |
| `Keywords` | AI, Action, Goal, Plan, GOAP |

```csharp
public class InstructionActionPlanRemoveGoal : Instruction
```

Creates a `Goal(name, 0f)` and calls `m_ActionPlan.RemoveGoal(goal, processor)`.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `Processor` | `PropertyGetGameObject` | Target Processor |
| `Action Plan` | `ActionPlan` (direct reference) | Target Action Plan asset |
| `Name` | `IdString` | Goal name identifier to remove |

---

## 4. Class Reference Summary

| Type | File | Base Class |
|---|---|---|
| `EventProcessorStart` | `Events/EventProcessorStart.cs` | `VisualScripting.Event` |
| `EventProcessorFinish` | `Events/EventProcessorFinish.cs` | `VisualScripting.Event` |
| `ConditionProcessorIsRunning` | `Conditions/ConditionProcessorIsRunning.cs` | `Condition` |
| `InstructionProcessorUpdate` | `Instructions/InstructionProcessorUpdate.cs` | `Instruction` |
| `InstructionActionPlanAddGoal` | `Instructions/InstructionActionPlanAddGoal.cs` | `Instruction` |
| `InstructionActionPlanRemoveGoal` | `Instructions/InstructionActionPlanRemoveGoal.cs` | `Instruction` |
