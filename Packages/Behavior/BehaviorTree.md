# BehaviorTree — Behavior Tree Subsystem

**Namespace:** `GameCreator.Runtime.Behavior`  
**Source:** `Nodes/BehaviorTree/` and `Assets/BehaviorTree.cs`

---

## 1. Overview

Behavior Trees implement hierarchical composite control flow. The graph is a tree where the root `NodeBehaviorTreeEntry` delegates to a single child, and composite nodes (Selector, Sequence, Parallel) orchestrate their children.

```
         Entry
           |
      Composite
      /    |    \
   Task  Decorator  Subgraph
           |
          Task
```

**Status propagation:**
- `Ready` → initial state
- `Running` → in progress
- `Success` / `Failure` → terminal outcomes

---

## 2. Graph Asset

### `BehaviorTree` — `Assets/BehaviorTree.cs`

```csharp
[CreateAssetMenu(fileName = "My Behavior Tree", menuName = "Game Creator/Behavior/Behavior Tree")]
public class BehaviorTree : Graph
```

| Member | Description |
|---|---|
| `Reset()` | Initializes `m_Nodes` with a single `NodeBehaviorTreeEntry` |
| `Run(Processor)` | Runs `m_Nodes[0].Run(processor, this)` |
| `Abort(Processor)` | Aborts `m_Nodes[0]` |

---

## 3. Node Types

### 3.1 Base — `TNodeBehaviorTree` — `Nodes/BehaviorTree/TNodeBehaviorTree.cs`

```csharp
public abstract class TNodeBehaviorTree : TNode
```
- `Cancel()`: sets status to `Failure` if currently `Running`.

### 3.2 Entry — `NodeBehaviorTreeEntry` — `Nodes/BehaviorTree/NodeBehaviorTreeEntry.cs`

| Property | Value |
|---|---|
| `TypeId` | `"behavior-tree:entry"` |
| Outputs | `[OutputPortBehaviorTreeDefault]` |

**Update logic:**
- If status is `Success`/`Failure`, return immediately (memoized).
- If no output connections, return `Success`.
- Otherwise run the first connected child node.

### 3.3 Composite — `NodeBehaviorTreeComposite` — `Nodes/BehaviorTree/NodeBehaviorTreeComposite.cs`

| Property | Value |
|---|---|
| `TypeId` | `"behavior-tree:composite"` |
| Inputs | `[InputPortBehaviorTreeDefault]` |
| Outputs | `[OutputPortBehaviorTreeComposite]` (multiple connections allowed) |
| Fields | `Stop m_Stop`, `RunConditionsList m_Conditions`, `TComposite m_Composite` |

**Update logic:**
1. If conditions pass → delegate to `m_Composite.Run(this, processor, graph)`.
2. If conditions fail and `Stop.WhenComplete` + currently `Running` → let the composite finish.
3. Otherwise → abort children and return `Failure`.

**`Stop` behavior:**
- `Stop.Immediately` — abort and fail right away when conditions become false.
- `Stop.WhenComplete` — let the currently running composite finish.

### 3.4 Decorator — `NodeBehaviorTreeDecorator` — `Nodes/BehaviorTree/NodeBehaviorTreeDecorator.cs`

| Property | Value |
|---|---|
| `TypeId` | `"behavior-tree:decorator"` |
| Inputs | `[InputPortBehaviorTreeDefault]` |
| Outputs | `[OutputPortBehaviorTreeDefault]` (single connection) |
| Fields | `TDecorator m_Decorator` |

**Update logic:**
1. If `m_Decorator.Conditions()` passes → run child.
2. Return `m_Decorator.Run(childStatus, ...)`.

### 3.5 Task — `NodeBehaviorTreeTask` — `Nodes/BehaviorTree/NodeBehaviorTreeTask.cs`

| Property | Value |
|---|---|
| `TypeId` | `"behavior-tree:task"` |
| Inputs | `[InputPortBehaviorTreeDefault]` |
| Fields | `Stop m_Stop`, `RunConditionsList m_Conditions`, `RunInstructionsList m_Instructions` |

**Update logic:**
1. Memoized return on `Success`/`Failure`.
2. If conditions pass:
   - `Ready` → launch instructions as a `RunnerConfig`, store `ValueBehaviorTreeTask`, return `Running`.
   - `Running` → check `IsRunning`, return `Running` or `Success`.
3. If conditions fail with `WhenComplete` + `Running` → let it finish.
4. Otherwise → abort and return `Failure`.

### 3.6 Subgraph — `NodeBehaviorTreeSubgraph` — `Nodes/BehaviorTree/NodeBehaviorTreeSubgraph.cs`

| Property | Value |
|---|---|
| `TypeId` | `"behavior-tree:subgraph"` |
| `Subgraph` | Returns the assigned `Graph` asset |
| Fields | `Stop m_Stop`, `RunConditionsList m_Conditions`, `Graph m_Graph` |

Delegates execution to the referenced subgraph. Conditions+Stop logic matches the composite pattern.

---

## 4. Composite Strategies — `Nodes/BehaviorTree/Composites/`

All composites extend `TComposite`:

```csharp
public abstract class TComposite
{
    public abstract Status Run(TNode node, Processor processor, Graph graph);
}
```

### 4.1 `CompositeSelector` — `Composites/CompositeSelector.cs`

Executes children in order. Returns `Success`/`Running` on the first child that doesn't `Failure`. Aborts remaining children once one succeeds.

| Attribute | Value |
|---|---|
| `Title` | Selector |
| `Description` | "Executes the first successful node from its children" |

Uses `ValueBehaviorTreeShuffle` for deterministic ordering (base = identity mapping).

### 4.2 `CompositeSequence` — `Composites/CompositeSequence.cs`

Executes children in order. Stops and returns `Failure` on the first child that `Failure`. Breaks on `Running`.

| Attribute | Value |
|---|---|
| `Title` | Sequence |
| `Description` | "Executes its child nodes in sequence as long as they are successful" |

### 4.3 `CompositeParallel` — `Composites/CompositeParallel.cs`

Executes **all** children in a single tick. Collects success/failure counts.

| Attribute | Value |
|---|---|
| `Title` | Parallel |
| `Description` | "Executes all of its children at the same time" |

**Success modes** (`SuccessWhen` enum):

| Mode | Success if |
|---|---|
| `AtLeastOneSuccess` | `numSuccess > 0` |
| `AtLeastOneFailure` | `numFailure > 0` |
| `AllSuccess` | `numFailure == 0` |
| `AllFailure` | `numSuccess == 0` |
| `MoreSuccess` | `numSuccess > numFailure` |
| `MoreFailure` | `numFailure > numSuccess` |
| `AlwaysSuccess` | unconditionally |
| `AlwaysFailure` | unconditionally |

Returns `Running` if not all children have completed.

### 4.4 `CompositeRandomSelector` — `Composites/CompositeRandomSelector.cs`

Extends `CompositeSelector`. Overrides `GetIndex` to use the shuffled index from `ValueBehaviorTreeShuffle`.

| Attribute | Value |
|---|---|
| `Title` | Random Selector |

### 4.5 `CompositeRandomSequence` — `Composites/CompositeRandomSequence.cs`

Extends `CompositeSequence`. Overrides `GetIndex` to use the shuffled index.

| Attribute | Value |
|---|---|
| `Title` | Random Sequence |

---

## 5. Decorator Strategies — `Nodes/BehaviorTree/Decorators/`

All decorators extend `TDecorator`:

```csharp
public abstract class TDecorator
{
    public abstract bool Conditions(TNode node, Processor processor, Graph graph);
    public abstract Status Run(Status status, TNode node, Processor processor, Graph graph);
}
```

| Decorator | File | Conditions | Run() Logic |
|---|---|---|---|
| `DecoratorInvert` | `Decorators/DecoratorInvert.cs` | `true` | Swaps `Success`↔`Failure` |
| `DecoratorSuccess` | `Decorators/DecoratorSuccess.cs` | `true` | All non-`Running` → `Success` |
| `DecoratorFail` | `Decorators/DecoratorFail.cs` | `true` | All non-`Running` → `Failure` |
| `DecoratorRunning` | `Decorators/DecoratorRunning.cs` | `true` | Clears children, returns `Running` (always restart) |
| `DecoratorRepeat` | `Decorators/DecoratorRepeat.cs` | `currentCycles < maxCycles` | Increments counter; returns child status when done, `Running` otherwise |
| `DecoratorWhileSuccess` | `Decorators/DecoratorWhileSuccess.cs` | `status != Failure` | Clears children on `Success`, keeps `Running` |
| `DecoratorWhileFail` | `Decorators/DecoratorWhileFail.cs` | `status != Success` | Clears children on `Failure`, keeps `Running` |

### `DecoratorRepeat` detail — `Decorators/DecoratorRepeat.cs`

- `PropertyGetInteger m_Times` — max repetitions (via `GetDecimalInteger.Create(5)`)
- Uses `ValueBehaviorTreeCycles` to count cycles
- Forces minimum 1 repetition

---

## 6. Port Definitions — `Nodes/BehaviorTree/Ports/`

| Port | Allowance | WireShape | Position | Accepts |
|---|---|---|---|---|
| `InputPortBehaviorTreeDefault` | Single | Linear | Top | `OutputPortBehaviorTreeDefault`, `OutputPortBehaviorTreeComposite` |
| `OutputPortBehaviorTreeDefault` | Single | Linear | Bottom | — |
| `OutputPortBehaviorTreeComposite` | Multiple | Linear | Bottom | — |

---

## 7. Runtime Values — `Classes/Data/Values/BehaviorTree/`

| Class | Interfaces | Purpose |
|---|---|---|
| `ValueBehaviorTreeTask` | `IValue, ICancellable` | Tracks `Task` status for task nodes |
| `ValueBehaviorTreeCycles` | `IValue` | Counts repetition cycles for `DecoratorRepeat` |
| `ValueBehaviorTreeShuffle` | `IValue` | Fisher-Yates shuffle permutation for random composites |
