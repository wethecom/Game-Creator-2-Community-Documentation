# ActionPlan — GOAP Goal-Oriented Action Planning

**Namespace:** `GameCreator.Runtime.Behavior`  
**Source:** `Nodes/ActionPlan/` and `Assets/ActionPlan.cs`

---

## 1. Overview

ActionPlan implements a **Goal-Oriented Action Planning (GOAP)** system. The graph consists of:

- A **root** node that holds goals and runs the planner
- **Task** nodes (instructions or subgraph) that represent actions
- **Pre-condition** and **post-condition** nodes that define belief transitions

```
                          ┌──────────────┐
                          │   Root        │
                          │ (planner)     │
                          └──────┬───────┘
                                 │
                    ┌────────────┼────────────┐
                    │            │            │
               ┌────▼───┐  ┌────▼───┐  ┌────▼───┐
               │ Task A  │  │ Task B  │  │ Task C  │
               │ (cost)  │  │ (cost)  │  │ (cost)  │
               └─┬──┬────┘  └─┬──┬────┘  └─┬──┬────┘
              pre  post     pre  post     pre  post
```

The planner performs a brute-force search over task sequences to find the lowest-cost plan that satisfies an active goal.

---

## 2. Graph Asset

### `ActionPlan` — `Assets/ActionPlan.cs`

```csharp
[CreateAssetMenu(fileName = "My Action Plan", menuName = "Game Creator/Behavior/Action Plan")]
public class ActionPlan : Graph
```

| Member | Description |
|---|---|
| `Thoughts m_Thoughts` | Initial belief state definitions |
| `Thoughts Thoughts { get; }` | Read-only accessor |
| `AddGoal(Goal, Processor)` | Adds a goal to the root node's runtime data |
| `RemoveGoal(Goal, Processor)` | Removes a goal |
| `Run(Processor)` | Runs `NodeActionPlanRoot` (index 0) |
| `Abort(Processor)` | Aborts root |

**Reset initializer:** Creates a `NodeActionPlanRoot` and `NodeActionPlanTaskInstructions`.

---

## 3. Node Types

### 3.1 Base — `TNodeActionPlan` — `Nodes/ActionPlan/TNodeActionPlan.cs`

```csharp
public abstract class TNodeActionPlan : TNode
```

| Member | Description |
|---|---|
| `abstract Beliefs Beliefs { get; }` | The belief set associated with this node |
| `abstract float GetCost(Args)` | Cost value for planning |
| `Cancel()` | Running → `Failure` |

### 3.2 Task Base — `TNodeActionPlanTask` — `Nodes/ActionPlan/TNodeActionPlanTask.cs`

```csharp
public abstract class TNodeActionPlanTask : TNodeActionPlan
```

| Member | Description |
|---|---|
| `PropertyGetDecimal m_Cost` | Cost of executing this task |
| `RunConditionsList m_Conditions` | Conditions checked before execution |
| `Outputs` | `[OutputPortActionPlanPreConditions, OutputPortActionPlanPostConditions]` |
| `Beliefs` | Always `null` (conditions are in separate nodes) |
| `GetPreConditions(Graph)` | Follows output port 0 to `NodeActionPlanPreConditions` |
| `GetPostConditions(Graph)` | Follows output port 1 to `NodeActionPlanPostConditions` |
| `ResolveBy(State, Graph)` | Checks if current state satisfies preconditions |
| `SetAsCurrentIndex(Processor, Graph)` | Stores this node's ID in `ValueStateMachineEnter` (bridging to StateMachine) |

### 3.3 Root — `NodeActionPlanRoot` — `Nodes/ActionPlan/NodeActionPlanRoot.cs`

| Property | Value |
|---|---|
| `TypeId` | `"action-plan:root"` |
| `Beliefs` | `null` |
| `GetCost()` | `0f` |

**Update logic:**
1. On first run, creates `ValueActionPlanRoot` (discovers all task IDs from graph).
2. If `Success`/`Failure`, calls `data.Restart()`.
3. If not `Running`, calls `data.Plan(processor, graph)` — runs the planner (see §4).
4. If a plan exists, iterates through `data.CurrentPlan.Sequence`, running each task node.
5. Returns `Running` while a task is in progress, `Failure` if a task fails, `Success` when all tasks complete.

### 3.4 Task (Instructions) — `NodeActionPlanTaskInstructions` — `Nodes/ActionPlan/NodeActionPlanTaskInstructions.cs`

| Property | Value |
|---|---|
| `TypeId` | `"action-plan:task"` |
| Fields | `string m_Name`, `RunInstructionsList m_Instructions` |

**Update logic:**
- `Ready` → check conditions, launch instructions → `Running`
- `Running` → check `ValueActionPlanTaskInstructions.IsRunning`
- `Cancel()` → abort the running task

### 3.5 Task (Subgraph) — `NodeActionPlanTaskSubgraph` — `Nodes/ActionPlan/NodeActionPlanTaskSubgraph.cs`

| Property | Value |
|---|---|
| `TypeId` | `"action-plan:subgraph"` |
| `Subgraph` | Returns the assigned `Graph` |
| Fields | `Graph m_Graph` |

Delegates `Update()` to `m_Graph.Run(processor)`.

### 3.6 Pre-Conditions — `NodeActionPlanPreConditions` — `Nodes/ActionPlan/NodeActionPlanPreConditions.cs`

| Property | Value |
|---|---|
| `TypeId` | `"action-plan:pre-conditions"` |
| Inputs | `[InputPortActionPlanPreConditions]` |
| `Beliefs` | Returns `m_Beliefs` (a `Beliefs` list) |
| `Update()` | Always returns `Success` |

### 3.7 Post-Conditions — `NodeActionPlanPostConditions` — `Nodes/ActionPlan/NodeActionPlanPostConditions.cs`

| Property | Value |
|---|---|
| `TypeId` | `"action-plan:post-conditions"` |
| Inputs | `[InputPortActionPlanPostConditions]` |
| `Beliefs` | Returns `m_Beliefs` |
| `Update()` | Always returns `Success` |

---

## 4. Planning Algorithm

Implemented in `ValueActionPlanRoot.Plan(processor, graph)` (`Classes/Data/Values/ActionPlan/ValueActionPlanRoot.cs`).

### 4.1 `Meditate` — building the initial state

```csharp
public State Meditate(Processor processor)
```
In `Thoughts` (`Classes/Thoughts/Thoughts.cs`). Iterates all `Thought` entries, evaluates each `PropertyGetBool`, and builds a `State` (a `HashSet<PropertyName>` of true beliefs).

### 4.2 Plan search — forward chaining

1. For each active **goal**, start from the initial `State`.
2. Build a candidate list of all task node IDs.
3. `SearchPath(Step, candidates, goal, processor, graph)`:
   - For each candidate task whose preconditions match the current state:
     - Compute the next state by applying post-conditions.
     - If the goal's belief is now true → record the path cost as an ending step.
     - Otherwise recurse with the remaining candidates.
4. Select the **minimum-cost** ending step.
5. Walk the `Step` linked list to build the `Plan.Sequence`.

**Cost function:** `Goal.Weight / Plan.Cost` (higher is better). The plan with the highest weight is selected.

### 4.3 Data structures

| Class | File | Role |
|---|---|---|
| `Goal` | `Values/ActionPlan/Goal.cs` | `IdString Name` + `float Weight` (struct) |
| `Plan` | `Values/ActionPlan/Plan.cs` | `List<IdString> Sequence`, `float Cost`, `State CompleteState`, `float Weight` |
| `State` | `Values/ActionPlan/State.cs` | `HashSet<PropertyName>` of true beliefs; supports `Get`, `Set`, `Copy`, `Apply(Beliefs)`, `Reset` |
| `Step` | `Values/ActionPlan/Step.cs` | Search tree node: `Id`, `Parent`, `Cost`, `ResolveState` |

---

## 5. Beliefs & Thoughts

### 5.1 `Belief` — `Classes/Beliefs/Belief.cs`

```csharp
[Serializable]
public class Belief : TPolymorphicItem<Belief>
```
- `IdString m_Name` — belief identifier
- `bool m_Value` — belief value (true/false)
- `IdString Name { get; }`, `bool Value { get; }`

### 5.2 `Beliefs` — `Classes/Beliefs/Beliefs.cs`

```csharp
public class Beliefs : TPolymorphicList<Belief>
```
- `Belief[] List`
- `Resolves(Belief preBelief)` — checks if any belief matches name+value
- `Resolves(Goal goal)` — checks if any true belief matches the goal name

### 5.3 `Thought` — `Classes/Thoughts/Thought.cs`

```csharp
[Serializable]
public class Thought : TPolymorphicItem<Thought>
```
- `IdString m_Name` — belief name
- `PropertyGetBool m_Value` — dynamic initial value expression
- `bool GetValue(Args)` — evaluates the property

### 5.4 `Thoughts` — `Classes/Thoughts/Thoughts.cs`

```csharp
public class Thoughts : TPolymorphicList<Thought>
```
- `State Meditate(Processor)` — evaluates all thoughts into a `State`

---

## 6. Port Definitions — `Nodes/ActionPlan/Ports/`

| Port | Allowance | WireShape | Position | Accepts |
|---|---|---|---|---|
| `InputPortActionPlanPreConditions` | Single | Bezier | Left | `OutputPortActionPlanPreConditions` |
| `InputPortActionPlanPostConditions` | Single | Bezier | Left | `OutputPortActionPlanPostConditions` |
| `OutputPortActionPlanPreConditions` | Single | Bezier | Left | — |
| `OutputPortActionPlanPostConditions` | Single | Bezier | Right | — |

---

## 7. Visual Scripting Instructions

| Instruction | File | Purpose |
|---|---|---|
| `InstructionActionPlanAddGoal` | `VisualScripting/Instructions/InstructionActionPlanAddGoal.cs` | Adds a named goal with weight to an ActionPlan |
| `InstructionActionPlanRemoveGoal` | `VisualScripting/Instructions/InstructionActionPlanRemoveGoal.cs` | Removes a named goal from an ActionPlan |

Both require a `Processor` reference and an `ActionPlan` asset reference.
