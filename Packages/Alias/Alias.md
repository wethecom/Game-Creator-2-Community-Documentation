# GameCreator.Runtime.Alias API Reference

**Namespace:** `GameCreator.Runtime.Alias`
**Assembly:** `GameCreator.Runtime.Alias`

The Alias system provides string-based ID aliasing — mapping human-readable IDs to GameObjects. Useful for referencing objects by name across scenes without hard references.

---

## Components

### `Alias`
- **File:** `Components/Alias.cs`
- **MonoBehaviour** that assigns a string ID to a GameObject.
- **Properties:** `string AliasID` — The alias identifier.

---

## Managers

### `AliasManager`
- **File:** `Managers/AliasManager.cs`
- **Singleton manager** that registers all `Alias` components and provides lookup by ID.
- **Methods:**
  - `Alias Register(GameObject target, string id)` — Register a GameObject with an alias.
  - `void Unregister(Alias alias)` — Remove an alias.
  - `GameObject Get(string id)` — Lookup a GameObject by alias ID.

---

## Instructions

### `InstructionAliasChangeID`
- **File:** `Instructions/InstructionAliasChangeID.cs`
- **VisualScripting instruction** that changes the alias ID of a GameObject at runtime.

---

## Properties

### `GetGameObjectAlias`
- **File:** `Properties/GetGameObjectAlias.cs`
- **PropertyGetGameObject** that resolves a GameObject by alias ID.

### `GetStringAliasID`
- **File:** `Properties/GetStringAliasID.cs`
- **PropertyGetString** that returns the alias ID of a GameObject.
