# GameCreator.Runtime.Variables API Reference

**Namespace:** `GameCreator.Runtime.Variables`

The Variables system provides a flexible data storage framework supporting two access patterns: **Name-based** (key-value) and **Index-based** (list/array). Variables are polymorphic, supporting multiple value types (bool, number, string, Vector3, Color, GameObject, etc.) with save/load support.

---

## Core Architecture

```
                        ┌─────────────────────┐
                        │      TValue          │  (abstract value wrapper)
                        ├─────────────────────┤
                        │ ValueBool, ValueNumber, ...  (concrete types)
                        └─────────────────────┘
                                 │
                        ┌───────┴───────┐
                        │   TVariable    │  (abstract - wraps TValue + metadata)
                        ├───────┬───────┤
                   NameVariable  IndexVariable
                        │           │
                   ┌────┴──┐  ┌────┴──────┐
                   │NameList│  │ IndexList  │  (TList<T> - template definitions)
                   └────┬───┘  └────┬──────┘
                        │           │
              ┌─────────┴─┐  ┌─────┴──────────┐
              │NameVariable│  │ListVariable     │  (Runtimes - live data)
              │Runtime     │  │Runtime          │
              └─────────┬──┘  └─────┬──────────┘
                        │           │
           ┌────────────┼───────────┼──────────────┐
           │            │           │               │
   LocalNameVariables  │   LocalListVariables   GlobalNameVariables
   (MonoBehaviour)     │   (MonoBehaviour)      (ScriptableObject)
                       │                        GlobalListVariables
              GlobalNameVariablesManager         (ScriptableObject)
              GlobalListVariablesManager
```

---

## Interfaces

### `IListVariable`
- **File:** `Interfaces/IListVariable.cs`
- Contract for index-addressable variable containers.
- **Members:**
  - `int Count` — Number of elements in the list.
  - `IdString TypeID` — The value type identifier for the list.
  - `void Register(Action<ListVariableRuntime.Change, int> callback)` — Subscribe to change events.
  - `void Unregister(Action<ListVariableRuntime.Change, int> callback)` — Unsubscribe from change events.

### `INameVariable`
- **File:** `Interfaces/INameVariable.cs`
- Contract for name-addressable variable containers.
- **Members:**
  - `void Register(Action<string> callback)` — Subscribe to change events (receives the changed variable name).
  - `void Unregister(Action<string> callback)` — Unsubscribe.

---

## Value Types (`Classes/Values/`)

### `TValue` (abstract)
- **File:** `Classes/Values/TValue.cs`
- **Base class for all variable value types.** Extends `TPolymorphicItem<TValue>`.
- **Properties:**
  - `object Value { get; set; }` — Get/set the value (triggers `EventChange` on set).
  - `IdString TypeID { get; }` — Unique type identifier.
  - `Type Type { get; }` — The CLR type this value wraps.
  - `bool CanSave { get; }` — Whether this type supports serialization.
  - `TValue Copy { get; }` — Deep copy factory.
- **Methods:**
  - `TValue CreateValue(IdString typeID, object value = default)` — Static factory.
  - `Type GetType(IdString typeID)` — Resolve CLR type from ID.
  - `IdString GetTypeIDFromValueType(Type type)` — Lookup ID from CLR type.
  - `IdString GetTypeIDFromObjectType(Type objectType)` — Lookup ID with conversion.
- **Events:**
  - `event Action<object> EventChange` — Fires when the value changes.

### Concrete Value Types

| Class | TypeID | CLR Type | File |
|---|---|---|---|
| `ValueBool` | `"boolean"` | `bool` | `Classes/Values/ValueBool.cs` |
| `ValueNumber` | `"number"` | `double` | `Classes/Values/ValueNumber.cs` |
| `ValueString` | `"string"` | `string` | `Classes/Values/ValueString.cs` |
| `ValueVector3` | `"vector3"` | `Vector3` | `Classes/Values/ValueVector3.cs` |
| `ValueColor` | `"color"` | `Color` | `Classes/Values/ValueColor.cs` |
| `ValueGameObject` | `"game-object"` | `GameObject` | `Classes/Values/ValueGameObject.cs` |
| `ValueSprite` | `"sprite"` | `Sprite` | `Classes/Values/ValueSprite.cs` |
| `ValueTexture` | `"texture"` | `Texture` | `Classes/Values/ValueTexture.cs` |
| `ValueMaterial` | `"material"` | `Material` | `Classes/Values/ValueMaterial.cs` |
| `ValueAudioClip` | `"audio-clip"` | `AudioClip` | `Classes/Values/ValueAudioClip.cs` |
| `ValueAnimClip` | `"animation-clip"` | `AnimationClip` | `Classes/Values/ValueAnimClip.cs` |
| `ValueNull` | `"null"` | `object` | `Classes/Values/ValueNull.cs` |

Each concrete `TValue` subclass:
- Has a static `TYPE_ID` field.
- Implements `Get()`, `Set()`, `Copy`, `ToString()`.
- Registers itself via `RegisterValueType()` in a `[RuntimeInitializeOnLoadMethod]` static method.

---

## Variable Types (`Classes/Variables/`)

### `TVariable` (abstract)
- **File:** `Classes/Variables/TVariable.cs`
- **Base class for individual variables.** Extends `TPolymorphicItem<TVariable>`.
- **Properties:**
  - `object Value { get; set; }` — The current value.
  - `IdString TypeID` → delegates to `m_Value.TypeID`.
  - `Type Type` → delegates to `m_Value.Type`.
  - `Texture Icon` — Retrieved from `ImageAttribute` on the value type.
  - `abstract string Title { get; }` — Display name.
  - `abstract TVariable Copy { get; }` — Deep copy.

### `NameVariable`
- **File:** `Classes/Variables/NameVariable.cs`
- A variable identified by a string name.
- **Constructor:** `NameVariable(string name, TValue value)`
- **Properties:**
  - `string Name` — The variable name.
  - `string Title` → `"{Name}: {Value}"`
  - `TVariable Copy` → Deep copy with name.

### `IndexVariable`
- **File:** `Classes/Variables/IndexVariable.cs`
- A variable accessed by positional index.
- **Constructor:** `IndexVariable(TValue value)`
- **Properties:**
  - `string Title` → `"{Value}"`

---

## Lists (`Classes/Lists/`)

### `TList<T>` (abstract)
- **File:** `Classes/Lists/TList.cs`
- **Base class for variable lists.** Extends `TPolymorphicList<T>`.
- **Members:**
  - `int Length` — Number of elements.
  - `T Get(int index)` — Get element at index.
  - `void Set(int index, T value)` — Set element at index.
  - `void Add(T value)` — Append element.
  - `void Remove(int index)` — Remove at index.

### `NameList`
- **File:** `Classes/Lists/NameList.cs`
- A `TList<NameVariable>`.
- **Properties:**
  - `string[] Names` — Array of all variable names.
  - `IdString[] TypeIds` — Array of all variable type IDs.

### `IndexList`
- **File:** `Classes/Lists/IndexList.cs`
- A `TList<IndexVariable>` with a uniform type ID.
- **Properties:**
  - `IdString TypeID` — The single type ID for all elements.

---

## Runtimes (`Classes/Runtimes/`)

### `TVariableRuntime<T>` (abstract)
- **File:** `Classes/Runtimes/TVariableRuntime.cs`
- **Base class for runtime variable containers.** Extends `IEnumerable<T>`.
- **Methods:**
  - `abstract void OnStartup()` — Initialize runtime data from template.

### `NameVariableRuntime`
- **File:** `Classes/Runtimes/NameVariableRuntime.cs`
- The runtime data store for name-based variables. Manages a `Dictionary<string, NameVariable>`.
- **Constructors:**
  - `NameVariableRuntime()` — Empty.
  - `NameVariableRuntime(NameList nameList)` — From template.
  - `NameVariableRuntime(params NameVariable[] nameList)` — From array.
- **Methods:**
  - `void OnStartup()` — Copies template variables into runtime dictionary. Supports nested access (`"group/variable"` → traverses `LocalNameVariables` on referenced `GameObject`).
  - `bool Exists(string name)` — Check if variable exists.
  - `object Get(string name)` — Get value by name. Supports dot-path traversal.
  - `void Set(string name, object value)` — Set value by name. Fires `EventChange`.
  - `string Title(string name)` — Get display title.
  - `Texture Icon(string name)` — Get icon texture.
- **Events:**
  - `event Action<string> EventChange` — Fires when a variable changes (argument is the variable name).

### `ListVariableRuntime`
- **File:** `Classes/Runtimes/ListVariableRuntime.cs`
- The runtime data store for index-based variables. Manages a `List<IndexVariable>`.
- **Enum `Change`:** `Set`, `Insert`, `Remove`, `Move`
- **Constructors:**
  - `ListVariableRuntime()` — Empty.
  - `ListVariableRuntime(IndexList indexList)` — From template.
  - `ListVariableRuntime(IdString typeID, params IndexVariable[] indexList)` — From array.
- **Methods:**
  - `void OnStartup()` — Copies template variables.
  - `object Get(int index)` — Get by index.
  - `void Set(int index, object value)` — Set by index.
  - `void Insert(int index, object value)` — Insert at index.
  - `void Push(object value)` — Append.
  - `void Remove(int index)` — Remove at index.
  - `void Move(int source, int destination)` — Move element.
  - `string Title(int index)` — Display title.
  - `Texture Icon(int index)` — Icon texture.
- **Properties:**
  - `int Count` — Number of elements.
  - `IdString TypeID` — The uniform type ID.
- **Events:**
  - `event Action<Change, int> EventChange` — Fires on mutations.

---

## Components (`Objects/Components/`)

### `TLocalVariables` (abstract)
- **File:** `Objects/Components/TLocalVariables.cs`
- **Base MonoBehaviour for local variable components.** Implements `IGameSave`.
- **Properties:**
  - `string SaveID` → From `SaveUniqueID`.
  - `LoadMode LoadMode` → `LoadMode.Lazy`.
- **Methods:**
  - `void ChangeId(IdString nextId)` — Change the save ID (only when not savable).

### `LocalNameVariables : TLocalVariables, INameVariable`
- **File:** `Objects/Components/LocalNameVariables.cs`
- **Unity Component.** Attach to a GameObject for local name-based variables.
- **Static Methods:**
  - `LocalNameVariables Create(GameObject target, NameVariableRuntime variables)` — Factory.
- **Instance Methods:**
  - `bool Exists(string name)` — Check variable exists.
  - `object Get(string name)` — Get value.
  - `void Set(string name, object value)` — Set value.
  - `void Register(Action<string> callback)` — Subscribe.
  - `void Unregister(Action<string> callback)` — Unsubscribe.
- **Save:** Uses `SaveSingleNameVariables`.

### `LocalListVariables : TLocalVariables, IListVariable`
- **File:** `Objects/Components/LocalListVariables.cs`
- **Unity Component.** Attach to a GameObject for local index-based variables.
- **Properties:**
  - `int Count` — Number of elements.
  - `IdString TypeID` — Uniform type ID.
- **Static Methods:**
  - `LocalListVariables Create(GameObject target, ListVariableRuntime variables)` — Factory.
- **Instance Methods:**
  - `object Get(int index)` — Get by index.
  - `object Get(IListGetPick pick, Args args)` — Get using picker.
  - `void Set(int index, object value)` — Set by index.
  - `void Set(IListSetPick pick, object value, Args args)` — Set using picker.
  - `void Insert(int index, object value)` — Insert.
  - `void Insert(IListGetPick pick, object value, Args args)` — Insert using picker.
  - `void Push(object value)` — Append.
  - `void Remove(int index)` — Remove by index.
  - `void Clear()` — Remove all.
  - `void Move(int source, int destination)` — Move elements.
  - `bool Contains(object value)` — Check if value exists.
  - `void Register(Action<ListVariableRuntime.Change, int> callback)` — Subscribe.
  - `void Unregister(Action<ListVariableRuntime.Change, int> callback)` — Unsubscribe.
- **Save:** Uses `SaveSingleListVariables`.

---

## ScriptableObject Assets (`Objects/Asset/`)

### `TGlobalVariables` (abstract)
- **File:** `Objects/Asset/TGlobalVariables.cs`
- **Base ScriptableObject for global variable assets.**
- **Properties:**
  - `IdString UniqueID` — From `SaveUniqueID`.
  - `bool Save` — Whether persistence is enabled.

### `GlobalNameVariables : TGlobalVariables, INameVariable`
- **File:** `Objects/Asset/GlobalNameVariables.cs`
- **ScriptableObject asset** for global name-based variable definitions.
- **Create via:** Assets > Create > Game Creator > Variables > Name Variables
- **Properties:**
  - `string[] Names` — All variable names in the template.
- **Methods:**
  - `bool Exists(string name)` → Delegates to `GlobalNameVariablesManager`.
  - `object Get(string name)` → Delegates to manager.
  - `void Set(string name, object value)` → Delegates to manager.
  - `void Register(Action<string> callback)` → Subscribe via manager.
  - `void Unregister(Action<string> callback)` → Unsubscribe via manager.

### `GlobalListVariables : TGlobalVariables, IListVariable`
- **File:** `Objects/Asset/GlobalListVariables.cs`
- **ScriptableObject asset** for global list-based variable definitions.
- **Create via:** Assets > Create > Game Creator > Variables > List Variables
- **Properties:**
  - `IdString TypeID` — Uniform type ID from the index list template.
  - `int Count` → Delegates to `GlobalListVariablesManager`.
- **Methods:**
  - `object Get(int index)` / `Get(IListGetPick, Args)` → Delegates to manager.
  - `void Set(int index, object val)` / `Set(IListSetPick, object, Args)` → Delegates.
  - `void Insert(int index, object val)` / `Insert(IListGetPick, object, Args)` → Delegates.
  - `void Push(object value)` → Delegates.
  - `void Remove(int index)` / `Remove(IListGetPick, Args)` → Delegates.
  - `void Clear()` → Delegates.
  - `void Move(int source, int dest)` / `Move(IListGetPick, IListGetPick, Args)` → Delegates.
  - `bool Contains(object value)` → Delegates.
  - `void Register(Action<ListVariableRuntime.Change, int> callback)` → Subscribe.
  - `void Unregister(Action<ListVariableRuntime.Change, int> callback)` → Unsubscribe.

---

## Managers (`Managers/`)

### `GlobalNameVariablesManager`
- **File:** `Managers/GlobalNameVariablesManager.cs`
- **Singleton MonoBehaviour.** Manages all `GlobalNameVariables` assets at runtime.
- **Auto-initialized** before scene load.
- **Methods:**
  - `bool Exists(GlobalNameVariables asset, string name)` — Check variable.
  - `object Get(GlobalNameVariables asset, string name)` — Get value.
  - `string Title(GlobalNameVariables asset, string name)` — Display title.
  - `Texture Icon(GlobalNameVariables asset, string name)` — Icon.
  - `void Set(GlobalNameVariables asset, string name, object value)` — Set value. Marks for save if `asset.Save`.
  - `void Register(GlobalNameVariables asset, Action<string> callback)` — Subscribe.
  - `void Unregister(GlobalNameVariables asset, Action<string> callback)` — Unsubscribe.
- **Save:** Implements `IGameSave` with ID `"global-name-variables"`, save type `SaveGroupNameVariables`.

### `GlobalListVariablesManager`
- **File:** `Managers/GlobalListVariablesManager.cs`
- **Singleton MonoBehaviour.** Manages all `GlobalListVariables` assets at runtime.
- **Auto-initialized** before scene load.
- **Methods:**
  - `object Get(GlobalListVariables asset, int index)` — Get by index.
  - `object Get(GlobalListVariables asset, IListGetPick pick, Args args)` — Get using picker.
  - `object Get(GlobalListVariables asset, IListSetPick pick, Args args)` — Get using set-picker.
  - `void Set(GlobalListVariables asset, int index, object value)` — Set by index.
  - `void Set(GlobalListVariables asset, IListSetPick pick, object value, Args args)` — Set with picker.
  - `void Insert(GlobalListVariables asset, int index, object value)` — Insert.
  - `void Insert(GlobalListVariables asset, IListGetPick pick, object value, Args args)` — Insert with picker.
  - `void Push(GlobalListVariables asset, object value)` — Append.
  - `void Remove(GlobalListVariables asset, int index)` — Remove.
  - `void Clear(GlobalListVariables asset)` — Clear all.
  - `void Move(GlobalListVariables asset, int source, int dest)` — Move.
  - `int Count(GlobalListVariables asset)` — Element count.
  - `bool Contains(GlobalListVariables asset, object value)` — Check contains.
  - `void Register(GlobalListVariables asset, Action<ListVariableRuntime.Change, int>)` — Subscribe.
  - `void Unregister(GlobalListVariables asset, Action<ListVariableRuntime.Change, int>)` — Unsubscribe.
- **Save:** Implements `IGameSave` with ID `"global-list-variables"`, save type `SaveGroupListVariables`.

---

## Settings (`Settings/`)

### `VariablesSettings`
- **File:** `Settings/VariablesSettings.cs`
- **Asset repository** for variable settings (`AssetRepository<VariablesRepository>`).

### `VariablesRepository`
- **File:** `Settings/VariablesRepository.cs`
- **Repository** holding the `GlobalVariables` asset reference.

### `GlobalVariables`
- **File:** `Settings/GlobalVariables.cs`
- **Serializable container** for all global variable asset references.
- **Properties:**
  - `GlobalNameVariables[] NameVariables` — All name variable assets.
  - `GlobalListVariables[] ListVariables` — All list variable assets.
- **Methods:**
  - `GlobalNameVariables GetNameVariablesAsset(IdString itemID)` — Lookup by ID.
  - `GlobalListVariables GetListVariablesAsset(IdString itemID)` — Lookup by ID.
  - `void RequireInitialize()` — Build lookup dictionaries.

---

## Detectors (`Classes/Utilities/Detectors/`)

### `TDetectorNameVariable<T>` (abstract)
- **File:** `Classes/Utilities/Detectors/TDetectorNameVariable.cs`
- **Generic detector** for name variable changes.
- **Events:**
  - `event Action<string> EventOnChange` — Raised on detected change.
- **Methods:**
  - `void StartListening(Action<string> callback)` — Start monitoring.
  - `void StopListening(Action<string> callback)` — Stop monitoring.

### `TDetectorListVariable<T>` (abstract)
- **File:** `Classes/Utilities/Detectors/TDetectorListVariable.cs`
- **Generic detector** for list variable changes.
- **Events:**
  - `event Action EventOnChange` — Raised on detected change.
- **Methods:**
  - `void StartListening(Action callback, Args args)` — Start monitoring.
  - `void StopListening(Action callback, Args args)` — Stop monitoring.

### Concrete Detectors

| Class | File | Binds to |
|---|---|---|
| `DetectorGlobalNameVariable` | `DetectorGlobalNameVariable.cs` | `GlobalNameVariables` |
| `DetectorGlobalListVariable` | `DetectorGlobalListVariable.cs` | `GlobalListVariables` |
| `DetectorLocalNameVariable` | `DetectorLocalNameVariable.cs` | `LocalNameVariables` |
| `DetectorLocalListVariable` | `DetectorLocalListVariable.cs` | `LocalListVariables` |

---

## Collectors (`Classes/Utilities/Collectors/`)

### `CollectorListVariable`
- **File:** `Classes/Utilities/Collectors/CollectorListVariable.cs`
- **Serializable utility** for aggregating list variable data from either `LocalListVariables` or `GlobalListVariables`.
- **Enum selector:** `Type.LocalList` / `Type.GlobalList`
- **Methods:**
  - `List<object> Get(Args args)` — All elements from the selected list.
  - `int GetCount(Args args)` — Element count.
  - `IdString GetTypeId(Args args)` — Value type ID.
  - `void Fill(GameObject[] / object[] values)` — Clear and repopulate.
  - `void Clear(Args args)` — Remove all elements.
  - `void Remove(IListGetPick pick, Args args)` — Remove element via pick strategy.

---

## Save System (`Classes/Save/`)

| Class | File | Description |
|---|---|---|
| `SaveSingleNameVariables` | `SaveSingleNameVariables.cs` | Serializes a single `NameVariableRuntime` |
| `SaveSingleListVariables` | `SaveSingleListVariables.cs` | Serializes a single `ListVariableRuntime` |
| `SaveGroupNameVariables` | `SaveGroupNameVariables.cs` | Serializes multiple name variable groups (used by `GlobalNameVariablesManager`) |
| `SaveGroupListVariables` | `SaveGroupListVariables.cs` | Serializes multiple list variable groups (used by `GlobalListVariablesManager`) |

---

## Polymorphism System

### Field Get/Set (`Polymorphism/Fields/`)

**Base classes:**
- `TFieldGetVariable` — Base for variable getter fields.
- `TFieldSetVariable` — Base for variable setter fields.

**Concrete Get fields:**

| Class | Source | File |
|---|---|---|
| `FieldGetGlobalName` | `GlobalNameVariables` | `Fields/Get/FieldGetGlobalName.cs` |
| `FieldGetGlobalList` | `GlobalListVariables` | `Fields/Get/FieldGetGlobalList.cs` |
| `FieldGetLocalName` | `LocalNameVariables` | `Fields/Get/FieldGetLocalName.cs` |
| `FieldGetLocalList` | `LocalListVariables` | `Fields/Get/FieldGetLocalList.cs` |

**Concrete Set fields:**

| Class | Source | File |
|---|---|---|
| `FieldSetGlobalName` | `GlobalNameVariables` | `Fields/Set/FieldSetGlobalName.cs` |
| `FieldSetGlobalList` | `GlobalListVariables` | `Fields/Set/FieldSetGlobalList.cs` |
| `FieldSetLocalName` | `LocalNameVariables` | `Fields/Set/FieldSetLocalName.cs` |
| `FieldSetLocalList` | `LocalListVariables` | `Fields/Set/FieldSetLocalList.cs` |

### List Pick Get/Set (`Polymorphism/ListPick/`)

**Get pickers** (select an index from a list):

| Class | Strategy | File |
|---|---|---|
| `IListGetPick` | Interface | `ListPick/Get/IListGetPick.cs` |
| `TListGetPick` | Abstract base | `ListPick/Get/TListGetPick.cs` |
| `GetPickFirst` | First element | `ListPick/Get/GetPickFirst.cs` |
| `GetPickLast` | Last element | `ListPick/Get/GetPickLast.cs` |
| `GetPickIndex` | Specific index | `ListPick/Get/GetPickIndex.cs` |
| `GetPickRandom` | Random element | `ListPick/Get/GetPickRandom.cs` |

**Set pickers** (select where to insert/set):

| Class | Strategy | File |
|---|---|---|
| `IListSetPick` | Interface | `ListPick/Set/IListSetPick.cs` |
| `TListSetPick` | Abstract base | `ListPick/Set/TListSetPick.cs` |
| `SetPickFirst` | First position | `ListPick/Set/SetPickFirst.cs` |
| `SetPickLast` | Last position | `ListPick/Set/SetPickLast.cs` |
| `SetPickIndex` | Specific index | `ListPick/Set/SetPickIndex.cs` |
| `SetPickRandom` | Random position | `ListPick/Set/SetPickRandom.cs` |
| `SetPickInsertFirst` | Insert at first | `ListPick/Set/SetPickInsertFirst.cs` |
| `SetPickInsertLast` | Insert at last | `ListPick/Set/SetPickInsertLast.cs` |
| `SetPickInsertIndex` | Insert at index | `ListPick/Set/SetPickInsertIndex.cs` |

### Property Get/Set (`Polymorphism/Properties/`)

**Property Get variants** (4 each: `GlobalName`, `GlobalList`, `LocalName`, `LocalList`):

| Type | Files |
|---|---|
| `GetDecimal*` | `Get/Decimal/GetDecimal{GlobalName,GlobalList,LocalName,LocalList,LocalListLength,GlobalListLength}.cs` |
| `GetString*` | `Get/String/GetString{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetBool*` (incl. Any/Empty variants) | `Get/Bool/GetBool{GlobalName,GlobalList,LocalName,LocalList,GlobalListAny,GlobalListEmpty,LocalListAny,LocalListEmpty}.cs` |
| `GetGameObject*` | `Get/GameObject/GetGameObject{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetColor*` | `Get/Color/GetColor{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetDirection*` | `Get/Direction/GetDirection{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetPosition*` | `Get/Position/GetPosition{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetRotation*` | `Get/Rotation/GetRotation{Euler/Direction}{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetScale*` | `Get/Scale/GetScale{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetSprite*` | `Get/Sprite/GetSprite{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetTexture*` | `Get/Texture/GetTexture{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetMaterial*` | `Get/Material/GetMaterial{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetAudioClip*` | `Get/AudioClip/GetAudioClip{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `GetAnimationClip*` | `Get/AnimationClip/GetAnimation{GlobalName,GlobalList,LocalName,LocalList}.cs` |

**Property Set variants** (4 each: `GlobalName`, `GlobalList`, `LocalName`, `LocalList`):

| Type | Files |
|---|---|
| `SetNumber*` | `Set/Float/SetNumber{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetString*` | `Set/String/SetString{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetBool*` | `Set/Bool/SetBool{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetGameObject*` | `Set/GameObject/SetGameObject{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetColor*` | `Set/Color/SetColor{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetVector3*` | `Set/Vector3/SetVector3{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetSprite*` | `Set/Sprite/SetSprite{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetTexture*` | `Set/Texture/SetTexture{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetMaterial*` | `Set/Material/SetMaterial{GlobalName,GlobalList,LocalName,LocalList}.cs` |
| `SetAnimation*` | `Set/AnimationClip/SetAnimation{GlobalName,GlobalList,LocalName,LocalList}.cs` |

---

## Usage Summary

**Pattern:**
1. **Define** variables in a `GlobalNameVariables` / `GlobalListVariables` asset (ScriptableObject) or add a `LocalNameVariables` / `LocalListVariables` component to a GameObject.
2. **Access** at runtime via `Get`/`Set` methods on the component/asset (backed by manager singletons for globals).
3. **Listen** for changes using `Register`/`Unregister` or their detector wrapper classes.
4. **Save/Load** is automatic via `IGameSave` (globals saved by managers, locals saved per-component).
