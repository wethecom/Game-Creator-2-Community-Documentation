# UtilityBoard — Utility AI Subsystem

**Namespace:** `GameCreator.Runtime.Behavior`  
**Source:** `Nodes/UtilityBoard/` and `Assets/UtilityBoard.cs`

---

## 1. Overview

UtilityBoard implements a **score-based utility system**. Each utility node (Task or Subgraph) has a `Score` evaluator that combines a parameter value with an `AnimationCurve`. The graph selects the node with the highest score that also passes its conditions. If the selected node changes mid-execution, the previous node is aborted.

```
               ┌──────────────┐
               │    Root      │
               │  (runner)    │
               └──┬───┬───┬──┘
          ┌───────┘   │   └───────┐
       ┌──▼──┐   ┌───▼───┐   ┌───▼──┐
       │Task │   │Task   │   │Subgr.│
       │Score│   │Score  │   │Score │
       └─────┘   └───────┘   └──────┘
```

---

## 2. Graph Asset

### `UtilityBoard` — `Assets/UtilityBoard.cs`

```csharp
[CreateAssetMenu(fileName = "My Utility Board", menuName = "Game Creator/Behavior/Utility Board")]
public class UtilityBoard : Graph
```

| Member | Description |
|---|---|
| `PropertyGetDecimal m_Minimum` | Minimum score range (default `0`) |
| `PropertyGetDecimal m_Maximum` | Maximum score range (default `1`) |
| `GetMinimum(Args)` / `GetMaximum(Args)` | Evaluate the range bounds |
| `Run(Processor)` | Scores all utility nodes, selects highest-scoring valid candidate |
| `Abort(Processor)` | Aborts the currently running node |

**Run logic (detailed):**
1. Get or create `ValueUtilityBoardRoot` on node 0 (root).
2. For each node index ≥ 1 that is a `TNodeUtilityBoard`:
   a. Call `node.RecalculateScore(processor, graph)`.
   b. If score > current max and `node.CheckConditions(args)` passes → select this node.
3. If no candidate → return `Success`.
4. If the selected node differs from `runningNodeId` → abort the previous node.
5. Store selected node ID in `rootData.RunningNodeId`.
6. Run the selected node.

---

## 3. Node Types

### 3.1 Base — `TNodeUtilityBoard` — `Nodes/UtilityBoard/TNodeUtilityBoard.cs`

```csharp
public abstract class TNodeUtilityBoard : TNode
```

| Member | Description |
|---|---|
| `Score m_Score` | Score evaluator with curve |
| `RunConditionsList m_Conditions` | Conditions that gate execution |
| `Cancel()` | Running → `Ready` |
| `abstract IValueWithScore RequireData(Processor)` | Gets or creates a value store for this node |
| `CheckConditions(Args)` | Evaluates `m_Conditions` |
| `RecalculateScore(Processor, Graph)` | Evaluates score via `m_Score.Evaluate()`, stores in `IValueWithScore.Score` |

### 3.2 Root — `NodeUtilityBoardRoot` — `Nodes/UtilityBoard/NodeUtilityBoardRoot.cs`

| Property | Value |
|---|---|
| `TypeId` | `"utility-board:root"` |
| `RecalculateScore()` | Returns `float.MinValue` (never selected) |
| `RequireData()` | Returns `null` |
| `Update()` | Always `Success` |
| `Cancel()` | No-op |

### 3.3 Task — `NodeUtilityBoardTask` — `Nodes/UtilityBoard/NodeUtilityBoardTask.cs`

| Property | Value |
|---|---|
| `TypeId` | `"utility-board:task"` |
| Fields | `string m_Name`, `RunInstructionsList m_OnExit`, `RunInstructionsList m_Instructions` |

**Update logic:**
- `Ready` → runs `m_Instructions`, creates `ValueUtilityBoardTask`, returns `Running`.
- `Running` → checks `IsRunning`; if done, runs `OnExit`, returns `Success`.
- `Cancel()` → runs `OnExit` if running, aborts task.

### 3.4 Subgraph — `NodeUtilityBoardSubgraph` — `Nodes/UtilityBoard/NodeUtilityBoardSubgraph.cs`

| Property | Value |
|---|---|
| `TypeId` | `"utility-board:subgraph"` |
| `Subgraph` | Returns the assigned `Graph` |
| Fields | `Graph m_Graph` |

**Update logic:**
- `Success`/`Failure` → memoized return.
- Otherwise delegates to `m_Graph.Run(processor)`.
- `Cancel()` → aborts subgraph.

---

## 4. Score Evaluation — `Nodes/UtilityBoard/Curves/Score.cs`

```csharp
public class Score : ISerializationCallbackReceiver
```

| Member | Description |
|---|---|
| `PropertyGetDecimal m_Value` | Raw input value (default: `GetDecimalParameter`) |
| `AnimationCurve m_Curve` | Normalized response curve (0..1 input → 0..1 output) |
| `Evaluate(Args, UtilityBoard)` | Returns the scored value |

**Evaluation formula:**
1. Get raw `value` from `m_Value`.
2. `normalized = InverseLerp(minimum, maximum, value)` — maps from graph's min/max range to 0..1.
3. `curved = m_Curve.Evaluate(normalized)` — applies the animation curve.
4. `result = Lerp(minimum, maximum, curved)` — maps back to the graph's range.

The curve keys are clamped to 0..1 on serialization.

---

## 5. Runtime Values — `Classes/Data/Values/UtilityBoard/`

| Class | File | Purpose |
|---|---|---|
| `IValueWithScore` | `Values/UtilityBoard/IValueWithScore.cs` | Interface: `IValue` + `float Score { get; set; }` |
| `ValueUtilityBoardRoot` | `Values/UtilityBoard/ValueUtilityBoardRoot.cs` | Stores `IdString RunningNodeId` |
| `ValueUtilityBoardSubgraph` | `Values/UtilityBoard/ValueUtilityBoardSubgraph.cs` | Stores `float Score` |
| `ValueUtilityBoardTask` | `Values/UtilityBoard/ValueUtilityBoardTask.cs` | Stores `float Score` + `Task` tracking; `ICancellable` |
