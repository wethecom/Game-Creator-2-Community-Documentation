# StateMachine — State Machine Subsystem

**Namespace:** `GameCreator.Runtime.Behavior`  
**Source:** `Nodes/StateMachine/` and `Assets/StateMachine.cs`

---

## 1. Overview

StateMachine implements finite / hierarchical state machines. Nodes are connected with Bezier wires. The graph requires exactly one **Enter** node and one **Exit** node (generated on `Reset()`). States can contain instructions (`OnEnter`, `OnUpdate`, `OnExit`) and transition via **Conditions** or **Elbow** nodes.

```
Enter ──► StateA ──► Elbow ──► StateB ──► Exit
           │                    ▲
           │                    │
           └── Conditions ──────┘
```

**Transition checking:**
- `Check.EveryCycle` — re-evaluates transitions only when the state starts a new cycle.
- `Check.EveryFrame` — re-evaluates transitions every tick while `Running`.

---

## 2. Graph Asset

### `StateMachine` — `Assets/StateMachine.cs`

```csharp
[CreateAssetMenu(fileName = "My State Machine", menuName = "Game Creator/Behavior/State Machine")]
public class StateMachine : Graph
```

| Constant | Value | Description |
|---|---|---|
| `INDEX_ENTER` | `0` | Index of the Enter node |
| `INDEX_EXIT` | `1` | Index of the Exit node |

| Member | Description |
|---|---|
| `Run(Processor)` | Reads `ValueStateMachineEnter.CurrentNodeId` to resume; runs enter node if empty |
| `Abort(Processor)` | Aborts the currently running node |

**Run logic:**
1. Read `ValueStateMachineEnter` from the Enter node.
2. If no current node → run Enter node (which probes all outgoing connections for valid transitions).
3. If current node → run that node (which may transition to a new state).
4. Return `Success` if Exit node's status is `Success`, else `Running`.

---

## 3. Node Types

### 3.1 Base — `TNodeStateMachine` — `Nodes/StateMachine/TNodeStateMachine.cs`

```csharp
public abstract class TNodeStateMachine : TNode
```

| Member | Description |
|---|---|
| `Cancel()` | Running → `Success` |
| `SetAsCurrentIndex(Processor, Graph)` | Writes `this.Id` into `ValueStateMachineEnter.CurrentNodeId` on the Enter node |
| `abstract bool TryRun(Processor, Graph, BeforeRunHandle)` | Transition probe — returns `true` if this node can run |

**`BeforeRunHandle`** = `delegate void BeforeRunHandle(Processor)` — invoked before a transition.

### 3.2 Enter — `NodeStateMachineEnter` — `Nodes/StateMachine/NodeStateMachineEnter.cs`

| Property | Value |
|---|---|
| `TypeId` | `"state-machine:enter"` |
| Outputs | `[OutputPortStateMachineMultiple]` |

**Update logic:**
- Iterates all output connections, calling `candidate.TryRun(processor, graph, null)` on each.
- Returns `Ready` if any candidate accepts, `Running` otherwise.

**`TryRun`:** invokes `beforeEnter`, then calls `Run()`.

### 3.3 Exit — `NodeStateMachineExit` — `Nodes/StateMachine/NodeStateMachineExit.cs`

| Property | Value |
|---|---|
| `TypeId` | `"state-machine:exit"` |
| Inputs | `[InputPortStateMachineMultiple]` |

**Update logic:** Calls `SetAsCurrentIndex()`, returns `Success`. The graph-level `Run()` reads this to determine completion.

### 3.4 State — `NodeStateMachineState` — `Nodes/StateMachine/NodeStateMachineState.cs`

| Property | Value |
|---|---|
| `TypeId` | `"state-machine:state"` |
| Inputs | `[InputPortStateMachineMultiple]` |
| Outputs | `[OutputPortStateMachineMultiple]` |
| Fields | `string m_Name`, `Check m_Check`, `RunConditionsList m_Conditions`, `RunInstructionsList m_OnEnter`, `m_OnExit`, `m_Instructions` |

**Update logic:**

| Status | Action |
|---|---|
| `Ready` | Calls `RunOnEnter()`, then `RunOnUpdate()` → `Running` |
| `Running` | Checks transitions via output connections based on `m_Check` mode; if a transition succeeds, calls `RunOnExit()` on the outgoing state, aborts self, returns `Ready`. Otherwise returns `Running`. |

**Transition check:**
- `Check.EveryCycle`: checked only on the first `Running` tick.
- `Check.EveryFrame`: checked every `Running` tick.

**`TryRun`:** checks `m_Conditions`; returns `false` if conditions fail.

### 3.5 Conditions — `NodeStateMachineConditions` — `Nodes/StateMachine/NodeStateMachineConditions.cs`

| Property | Value |
|---|---|
| `TypeId` | `"state-machine:conditions"` |
| Inputs | `[InputPortStateMachineMultiple]` |
| Outputs | `[OutputPortStateMachineMultiple]` |

A passthrough node that gates transitions.

**`TryRun`:** evaluates `m_Conditions`; if true, probes each output connection's `TryRun` recursively. `Update()` always returns `Ready`.

### 3.6 Elbow — `NodeStateMachineElbow` — `Nodes/StateMachine/NodeStateMachineElbow.cs`

| Property | Value |
|---|---|
| `TypeId` | `"state-machine:elbow"` |
| Inputs | `[InputPortStateMachineSingle]` |
| Outputs | `[OutputPortStateMachineSingle]` |

A routing node used to change wire direction in the editor. `SetPortDirection(Vector2)` automatically calculates input/output `PortPosition` based on the direction vector.

**`TryRun`:** probes each output connection's `TryRun` recursively. `Update()` always returns `Ready`.

### 3.7 Subgraph — `NodeStateMachineSubgraph` — `Nodes/StateMachine/NodeStateMachineSubgraph.cs`

| Property | Value |
|---|---|
| `TypeId` | `"state-machine:subgraph"` |
| `Subgraph` | Returns the assigned `Graph` |
| Inputs | `[InputPortStateMachineMultiple]` |
| Outputs | `[OutputPortStateMachineMultiple]` |
| Fields | `Check m_Check`, `RunConditionsList m_Conditions`, `Graph m_Graph` |

**Update logic:**
1. Calls `SetAsCurrentIndex()`.
2. Delegates to `m_Graph.Run(processor)`.
3. When subgraph finishes (not `Running`), checks transitions based on `m_Check` mode.
4. While subgraph is `Running`, checks `EveryFrame` transitions.

**`TryRun`:** evaluates conditions, then runs. **`OnExit`:** aborts the subgraph.

---

## 4. Port Definitions — `Nodes/StateMachine/Ports/`

| Port | Allowance | WireShape | Position | Accepts |
|---|---|---|---|---|
| `InputPortStateMachineMultiple` | Multiple | Bezier | Left | `OutputPortStateMachineMultiple`, `OutputPortStateMachineSingle` |
| `InputPortStateMachineSingle` | Single | Bezier | Configurable | `OutputPortStateMachineMultiple`, `OutputPortStateMachineSingle` |
| `OutputPortStateMachineMultiple` | Multiple | Bezier | Right | — |
| `OutputPortStateMachineSingle` | Single | Bezier | Configurable | — |

---

## 5. Runtime Values — `Classes/Data/Values/StateMachine/`

| Class | File | Purpose |
|---|---|---|
| `ValueStateMachineEnter` | `Values/StateMachine/ValueStateMachineEnter.cs` | Stores `CurrentNodeId` — which state is active |
| `ValueStateMachineState` | `Values/StateMachine/ValueStateMachineState.cs` | Tracks `IsRunning` status of a state's update instructions; `ICancellable` |
