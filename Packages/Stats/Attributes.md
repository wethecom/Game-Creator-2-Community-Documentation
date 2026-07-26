# Attribute System

**Namespace:** `GameCreator.Runtime.Stats`

## Overview

Attributes represent quantifiable resources on a character (e.g., Health, Mana, Stamina). Each attribute has a current `Value` that is clamped between a `MinValue` and a dynamic `MaxValue` (which can be linked to a `Stat`).

```
Attribute ScriptableObject
  ├─ ID (IdString)
  ├─ AttributeData
  │    ├─ MinValue (double)
  │    ├─ MaxValue (Stat — nullable)
  │    └─ StartPercent (float 0..1)
  └─ AttributeInfo (TInfo)
       ├─ Name, Acronym, Description (PropertyGetString)
       ├─ Icon (PropertyGetSprite)
       └─ Color (Color)
```

---

## Attribute ScriptableObject

**File:** `ScriptableObjects/Attribute.cs`

| Property | Type | Description |
|----------|------|-------------|
| `ID` | `IdString` | Unique identifier |
| `Color` | `Color` | Display color from info |
| `StartPercent` | `float` | Initial fill (0..1) |
| `MinValue` | `double` | Hard minimum |
| `MaxValue` | `Stat` | Optional stat that defines the max (dynamic cap) |

**Methods:** `GetAcronym(Args)`, `GetName(Args)`, `GetDescription(Args)`, `GetIcon(Args)`

---

## AttributeData

**File:** `Classes/Data/AttributeData.cs`

Serializable data container embedded in the Attribute asset.

| Field | Type | Description |
|-------|------|-------------|
| `m_MinValue` | `double` | Minimum possible value |
| `m_MaxValue` | `Stat` | Optional Stat reference (value becomes the max) |
| `m_StartPercent` | `float` | Initial value as a percentage of max (0..1) |

---

## AttributeInfo

**File:** `Classes/Info/AttributeInfo.cs`

Extends `TInfo` — specifically for attributes. Defaults: Acronym `"ATT"`, Name `"Attribute Name"`, Description `"Description..."`.

---

## AttributeItem

**File:** `Classes/Lists/AttributeItem.cs`

Polymorphic item used inside `Class` to define an attribute instance with overridable defaults.

| Property | Type | Description |
|----------|------|-------------|
| `IsHidden` | `bool` | Hidden in override UI |
| `Attribute` | `Attribute` | The attribute asset reference |
| `MinValue` | `double` | Delegates to `Attribute.MinValue` |
| `MaxValue` | `Stat` | Delegates to `Attribute.MaxValue` |
| `StartPercent` | `double` | From `m_ChangeStartPercent` if enabled, else `Attribute.StartPercent` |
| `Title` | `string` | Display name (humanized ID) |

**Serialized:** `m_IsHidden`, `m_Attribute`, `m_ChangeStartPercent` (`EnablerRatio`)

---

## AttributeList

**File:** `Classes/Lists/AttributeList.cs`

```csharp
public class AttributeList : TPolymorphicList<AttributeItem>
```

| Member | Description |
|--------|-------------|
| `Length` | Number of attribute items |
| `Get(int)` | Returns `AttributeItem` at index |

---

## RuntimeAttributeData

**File:** `Classes/Traits/Attributes/RuntimeAttributeData.cs`

The live runtime instance of an attribute.

| Property | Type | Description |
|----------|------|-------------|
| `MinValue` | `double` | Fixed minimum from the asset |
| `MaxValue` | `double` | If `m_MaxValue` stat is set, reads `RuntimeStat.Value` dynamically; otherwise `0` |
| `Value` | `double` | Current value (clamped between Min/Max on set) |
| `Ratio` | `double` | `(Value - Min) / (Max - Min)` |

**Event:** `EventChange` — `Action<IdString, double>` (attribute ID + delta)

**Constructor:** Takes `Traits` and `AttributeItem`. If the attribute has a `MaxValue` stat, subscribes to `RuntimeStats.EventChange` to recalculate when the stat changes.

**Internal:** `SetValueWithoutNotify(double)` — sets value without firing event.

### Value Assignment Flow

```
Set Value:
  newValue = Clamp(input, MinValue, MaxValue)
  if ≈ oldValue → return
  m_Value = newValue
  EventChange?.Invoke(id, delta)

On MaxValue Stat Change:
  Clamp current value to new min/max range
  If changed → EventChange
```

---

## RuntimeAttributes

**File:** `Classes/Traits/Attributes/RuntimeAttributes.cs`

Collection of all runtime attribute instances on a Traits component.

| Property | Type | Description |
|----------|------|-------------|
| `Count` | `int` | Number of attributes |
| `LastChange` | `double` | Delta from the last attribute change event |
| `AttributesKeys` | `List<int>` | All attribute hashes |

**Event:** `EventChange` — `Action<IdString>` (attribute ID)

**Constructor:** Iterates `Class.AttributesLength`, creates `RuntimeAttributeData` for each. Applies overrides from `OverrideAttributes`. Detects duplicate IDs.

**Methods:**

| Method | Description |
|--------|-------------|
| `Get(IdString)` | Gets attribute by ID (throws if not found) |
| `Get(string)` | Gets attribute by string ID |
| `Get(int)` | Gets attribute by hash (internal, returns null if not found) |

---

## Override Classes

### OverrideAttributes

**File:** `Classes/Traits/Attributes/OverrideAttributes.cs`

Extends `TSerializableDictionary<IdString, OverrideAttributeData>`. `SyncWithClass(Class)` rebuilds the dictionary to match the class definition.

### OverrideAttributeData

**File:** `Classes/Traits/Attributes/OverrideAttributeData.cs`

| Property | Type | Description |
|----------|------|-------------|
| `ChangeStartPercent` | `bool` | Whether to override the start percent |
| `StartPercent` | `double` | Override value (0..1) |

---

## Value Type for Variables

**File:** `Classes/Values/ValueAttribute.cs`

`ValueAttribute` extends `TValue` for use in Game Creator's Variable system. Type ID: `"attribute"`.

---

## Memory & Serialization

**File:** `Classes/Memories/MemoryAttributes.cs`

Saves and restores all attribute values via `TokenAttributes`.

**File:** `Classes/Memories/Tokens/TokenAttributes.cs`

Serializes attribute state as:
```csharp
struct Entry { int hash; double value; }
```

On restore, writes each entry's `value` to `RuntimeAttributeData.Value`.
