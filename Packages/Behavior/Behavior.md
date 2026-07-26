# GameCreator Behavior Package — Architecture Overview

**Namespace:** `GameCreator.Runtime.Behavior`  
**Assembly:** `GameCreator.Runtime.Behavior`  
**Source root:** `Packages/Behavior/Runtime/`

---

## 1. Introduction

The Behavior package provides a unified graph-execution framework for authoring AI and reactive logic in GameCreator 2. It ships four graph types, each suited to a different design paradigm, all built on a shared node/port/connection architecture driven by the `Processor` MonoBehaviour.

| Graph Type | File | CreateAssetMenu | Paradigm |
|---|---|---|---|
| **BehaviorTree** | `Assets/BehaviorTree.cs` | `Game Creator/Behavior/Behavior Tree` | Hierarchical composite control flow |
| **ActionPlan** | `Assets/ActionPlan.cs` | `Game Creator/Behavior/Action Plan` | GOAP-style goal-oriented action planning |
| **StateMachine** | `Assets/StateMachine.cs` | `Game Creator/Behavior/State Machine` | Finite / hierarchical state machines |
| **UtilityBoard** | `Assets/UtilityBoard.cs` | `Game Creator/Behavior/Utility Board` | Score-based utility selection |

All four inherit from `Graph` (`Assets/Graph.cs`), a `ScriptableObject`.

---

## 2. Core Types

### 2.1 `Graph` — `Assets/Graph.cs`

Abstract `ScriptableObject` root for every behavior graph.

```csharp
public abstract class Graph : ScriptableObject
```

| Member | Description |
|---|---|
| `TNode[] m_Nodes` | Serialized node array (the graph's topology) |
| `Parameters m_Data` | Graph-scope parameter definitions |
| `TNode[] Nodes { get; }` | Public accessor for `m_Nodes` |
| `Parameters Data { get; }` | Public accessor for `m_Data` |
| `Status Run(Processor)` | Abstract — execute one iteration |
| `void Abort(Processor)` | Abstract — halt all running nodes |
| `TNode GetFromNodeId(IdString)` | Resolve a node by its unique `IdString` |
| `TNode GetFromPortId(Connection)` | Resolve the node that owns a given port `Connection` |

Lazy-builds two dictionaries (`m_NodeMap`, `m_PortMap`) on first lookup.

### 2.2 `Processor` — `Components/Processor.cs`

The MonoBehaviour that drives a `Graph` instance on a GameObject.

```csharp
public class Processor : MonoBehaviour
```

| Member | Description |
|---|---|
| `Graph m_Graph` | The assigned graph asset |
| `UpdateLoop m_Loop` | `Forever` / `Never` (whether to restart on completion) |
| `UpdateTime m_Update` | `EveryFrame` / `Interval` / `Manual` |
| `PropertyGetDecimal m_Interval` | Seconds between iterations when `UpdateTime.Interval` |
| `RuntimeData m_RuntimeData` | Per-processor runtime state store |
| `Status Status { get; }` | Current graph-level status |
| `RuntimeData RuntimeData { get; }` | Accessor for the runtime data store |
| `Args Args { get; }` | `Args(this.gameObject, this.gameObject)` |

**Update loop:**
1. On `Awake` → creates `Args` and calls `RuntimeData.OnStartup(m_Graph)`.
2. On `Update` → calls `Run()` based on `m_Update` mode.
3. `Run()` → invokes `EventBeforeIteration`, runs `m_Graph.Run(this)`, fires `EventStart`/`EventFinish` on transitions, and applies `m_Loop` restart logic.
4. `Tick()` → manual step (only when `UpdateTime.Manual`).
5. `Restart()` → aborts graph, clears runtime data, resets status to `Ready`.

**Events:**
- `EventBeforeIteration` / `EventAfterIteration` — per-tick
- `EventStart` / `EventFinish` — on status transitions in/out of `Running`

### 2.3 `TNode` — `Nodes/Shared/TNode.cs`

Abstract base class for every node in every graph type.

```csharp
public abstract class TNode : ISerializationCallbackReceiver
```

| Member | Description |
|---|---|
| `IdString m_Id` | Unique identifier (auto-generated via `UniqueID`) |
| `Vector2 m_Position` | Editor canvas position |
| `Ports m_Ports` | Input/output port collection |
| `Vector2 Position { get; }` | Canvas position |
| `IdString Id { get; }` | Node identity |
| `abstract PropertyName TypeId { get; }` | Human-readable type tag (e.g. `"behavior-tree:composite"`) |
| `Ports Ports { get; }` | Accessor for `m_Ports` |
| `virtual Graph Subgraph => null` | Override to return a nested `Graph` |
| `Status Run(Processor, Graph)` | Calls `Update()`, stores result in `RuntimeData` |
| `void Abort(Processor, Graph)` | Calls `Cancel()` |
| `void ClearNodes(Processor, Graph)` | Recursively resets status to `Ready` |
| `Status GetStatus(Processor)` | Reads status from `RuntimeData` |
| `T GetValue<T>(Processor)` | Reads typed value from `RuntimeData` |
| `abstract Status Update(Processor, Graph)` | Core logic — subclasses implement this |
| `abstract void Cancel(Processor, Graph)` | Cleanup on abort |
| `virtual TInputPort[] CreateInputs()` | Factory — override to define input ports |
| `virtual TOutputPort[] CreateOutputs()` | Factory — override to define output ports |

### 2.4 Ports & Connections — `Nodes/Shared/Ports/`

#### `Connection` — `.../Ports/Shared/Connection.cs`
A struct wrapping a string that identifies a port endpoint.
```csharp
public struct Connection : IEquatable<Connection>
```
- `Connection.NONE = new Connection(string.Empty)`
- Used as the key for port-to-node resolution in `Graph.GetFromPortId`.

#### `TPort` — `.../Ports/Shared/TPort.cs`
```csharp
public abstract class TPort : ISerializationCallbackReceiver
```
| Member | Description |
|---|---|
| `Connection m_Id` | The connection identity |
| `Connection Id { get; }` | Public accessor |
| `abstract PortMode Mode { get; }` | `Input` or `Output` |
| `abstract PortAllowance Allowance { get; }` | `Single` or `Multiple` |
| `abstract WireShape WireShape { get; }` | `Linear` or `Bezier` |
| `abstract PortPosition Position { get; set; }` | `Top`/`Right`/`Bottom`/`Left` |

#### `TInputPort` — `.../Ports/Shared/TInputPort.cs`
```csharp
public abstract class TInputPort : TPort
```
- `Mode` → `PortMode.Input`
- `AcceptTypes` → which `TOutputPort` subclasses can connect to this port
- `CanConnectFrom(TOutputPort)` → validation

#### `TOutputPort` — `.../Ports/Shared/TOutputPort.cs`
```csharp
public abstract class TOutputPort : TPort
```
- `Connection[] m_Connections` — array of connected input port IDs
- `Mode` → `PortMode.Output`

#### `Ports` — `.../Ports/Ports.cs`
```csharp
public class Ports
```
- `TInputPort[] Inputs { get; }`
- `TOutputPort[] Outputs { get; }`
- `GetInput<T>(Connection)` / `GetOutput<T>(Connection)` — typed lookup

### 2.5 Enums — `Enums/`

| Enum | Values | Used By |
|---|---|---|
| `Status` | `Ready`, `Running`, `Success`, `Failure` | Every node and graph |
| `UpdateLoop` | `Forever`, `Never` | `Processor` |
| `UpdateTime` | `EveryFrame`, `Interval`, `Manual` | `Processor` |
| `PortAllowance` | `Single`, `Multiple` | Ports |
| `PortMode` | `Input`, `Output` | Ports |
| `PortPosition` | `Top`, `Right`, `Bottom`, `Left` | Ports |
| `WireShape` | `Linear`, `Bezier` | Ports |
| `Check` | `EveryFrame`, `EveryCycle` | State machine nodes |
| `Stop` | `Immediately`, `WhenComplete` | Behavior tree nodes |

### 2.6 Runtime Data — `Classes/Data/`

#### `RuntimeData` — `Classes/Data/RuntimeData.cs`
Per-processor polymorphic store.

| Aspect | Details |
|---|---|
| `Parameter[] m_Overrides` | Serialized parameter overrides |
| `Dictionary<PropertyName, Parameter> m_Parameters` | Runtime parameter lookup |
| `Dictionary<IdString, Status> m_Status` | Per-node status map |
| `Dictionary<IdString, IValue> m_Values` | Per-node value store |
| `OnStartup(Graph)` | Syncs parameters from graph + subgraphs |
| `GetParameter(PropertyName)` / `SetParameter(PropertyName, object)` | Parameter access |
| `GetStatus(IdString)` / `SetStatus(IdString, Status)` | Status access |
| `GetValue<T>(IdString)` / `SetValue<T>(IdString, T)` | Typed value access |
| `SyncData(Graph)` | Recursively walks nodes to collect parameters |
| `Restart()` | Clears statuses, calls `Restart()` on all `IValue`s |

#### `Parameter` — `Classes/Data/Parameter.cs`
```csharp
public class Parameter : TVariable
```
- `string m_Name` — parameter identifier
- `string Name { get; }`, `string Title { get; }`
- `TValue m_Value` — inherited from `TVariable`

#### `Parameters` — `Classes/Data/Parameters.cs`
```csharp
public class Parameters : TPolymorphicList<Parameter>
```
- `Parameter[] List` — serialized list of parameters on a graph.

#### `IValue` — `Classes/Data/Values/IValue.cs`
```csharp
public interface IValue
{
    void Restart();
}
```

Every per-node runtime value implements this. The hierarchy:

**BehaviorTree:**
- `ValueBehaviorTreeTask` — `IValue, ICancellable` — tracks running `Task`
- `ValueBehaviorTreeCycles` — `IValue` — cycle counter for `DecoratorRepeat`
- `ValueBehaviorTreeShuffle` — `IValue` — Fisher-Yates shuffle indices

**ActionPlan:**
- `ValueActionPlanRoot` — `IValue` — goals dictionary, task set, current plan
- `ValueActionPlanTaskInstructions` — `IValue, ICancellable` — tracks running `Task`
- `Goal` — `struct` with `Name` + `Weight`
- `Plan` — `Sequence`, `Cost`, `CompleteState`, `Weight`
- `State` — `HashSet<PropertyName>` belief tracker
- `Step` — search tree node in planner: `Id`, `Parent`, `Cost`, `ResolveState`

**StateMachine:**
- `ValueStateMachineEnter` — `IValue` — stores `CurrentNodeId`
- `ValueStateMachineState` — `IValue, ICancellable` — tracks running `Task`

**UtilityBoard:**
- `IValueWithScore` — `IValue` + `float Score { get; set; }`
- `ValueUtilityBoardRoot` — `IValue` — stores `RunningNodeId`
- `ValueUtilityBoardSubgraph` — `IValueWithScore`
- `ValueUtilityBoardTask` — `IValueWithScore, ICancellable` — tracks running `Task`

---

## 3. Shared Architectural Patterns

### 3.1 Execution Model

Every graph type follows the same tick contract:

1. `Processor.Update()` → calls `Graph.Run(processor)`.
2. `Graph.Run()` → calls the root node's `Run(processor, graph)`.
3. `TNode.Run()` → calls abstract `Update()`, writes `Status` to `RuntimeData`.
4. Nodes read/write `Status` and `IValue` entries via `processor.RuntimeData`.
5. `Graph.Abort(processor)` → calls root node's `Abort()`, which calls `Cancel()` recursively.

### 3.2 Subgraph Support

Nodes that override `Subgraph` (e.g. `NodeBehaviorTreeSubgraph`, `NodeStateMachineSubgraph`, `NodeUtilityBoardSubgraph`) hold a reference to another `Graph` asset. When run, they delegate to the subgraph's `Run(processor)`. The `RuntimeData.SyncData` method recursively walks subgraphs to collect all parameters.

### 3.3 Node Cancellation Pattern

| Graph Type | Cancel behavior |
|---|---|
| `TNodeBehaviorTree` | Running → `Failure` |
| `TNodeActionPlan` | Running → `Failure` |
| `TNodeStateMachine` | Running → `Success` |
| `TNodeUtilityBoard` | Running → `Ready` |

### 3.4 Value Restart

All `IValue` implementations reset their mutable state in `Restart()`, called by `RuntimeData.Restart()` and `ValueActionPlanRoot.Restart()` (which resets `CurrentPlan`).

---

## 4. Class Hierarchy Summary

```
Graph (ScriptableObject)
├── BehaviorTree
├── ActionPlan
├── StateMachine
└── UtilityBoard

TNode (ISerializationCallbackReceiver)
├── TNodeBehaviorTree
│   ├── NodeBehaviorTreeEntry
│   ├── NodeBehaviorTreeComposite
│   ├── NodeBehaviorTreeDecorator
│   ├── NodeBehaviorTreeTask
│   └── NodeBehaviorTreeSubgraph
├── TNodeActionPlan
│   ├── NodeActionPlanRoot
│   ├── NodeActionPlanPreConditions
│   ├── NodeActionPlanPostConditions
│   └── TNodeActionPlanTask
│       ├── NodeActionPlanTaskInstructions
│       └── NodeActionPlanTaskSubgraph
├── TNodeStateMachine
│   ├── NodeStateMachineEnter
│   ├── NodeStateMachineExit
│   ├── NodeStateMachineState
│   ├── NodeStateMachineElbow
│   ├── NodeStateMachineConditions
│   └── NodeStateMachineSubgraph
└── TNodeUtilityBoard
    ├── NodeUtilityBoardRoot
    ├── NodeUtilityBoardTask
    └── NodeUtilityBoardSubgraph

TPort (ISerializationCallbackReceiver)
├── TInputPort
└── TOutputPort
```

---

## 5. Visual Scripting Integrations

All in `VisualScripting/` — see `VisualScripting.md`.

| Type | File | Category |
|---|---|---|
| `EventProcessorStart` | `Events/EventProcessorStart.cs` | `Behavior/On Processor Start` |
| `EventProcessorFinish` | `Events/EventProcessorFinish.cs` | `Behavior/On Processor Finish` |
| `ConditionProcessorIsRunning` | `Conditions/ConditionProcessorIsRunning.cs` | `Behavior/Is Processor Running` |
| `InstructionProcessorUpdate` | `Instructions/InstructionProcessorUpdate.cs` | `Behavior/Processor Update` |
| `InstructionActionPlanAddGoal` | `Instructions/InstructionActionPlanAddGoal.cs` | `Behavior/Action Plan/Add Goal` |
| `InstructionActionPlanRemoveGoal` | `Instructions/InstructionActionPlanRemoveGoal.cs` | `Behavior/Action Plan/Remove Goal` |

---

## 6. Property Types

All in `Properties/Get/*/` and `Properties/Set/*/` — see `Properties.md`. Each entry follows the pattern:

1. `PropertyTypeGet{T}` → reads a named parameter from `processor.RuntimeData.GetParameter()`
2. `PropertyTypeSet{T}` → writes via `processor.RuntimeData.SetParameter()`

Supported types: `Bool`, `Color`, `Decimal`, `Direction`, `GameObject`, `Location`, `Position`, `Rotation`, `Sprite`, `String`, `Texture` (Get); `Bool`, `Color`, `GameObject`, `Number`, `Sprite`, `String`, `Texture`, `Vector3` (Set).
