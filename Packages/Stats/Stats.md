# GameCreator Stats Package — Overview

**Namespace:** `GameCreator.Runtime.Stats`  
**Assembly:** `GameCreator.Runtime.Stats`  
**Source:** `Packages/Stats/Runtime/`

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Traits Component — The Hub](#traits-component)
3. [Class ScriptableObject — The Blueprint](#class-scriptableobject)
4. [Core Data Flow](#core-data-flow)
5. [Event System](#event-system)
6. [Serialization & Memory System](#serialization--memory-system)
7. [Modifier System Architecture](#modifier-system-architecture)
8. [Enums](#enums)
9. [Scriptable Objects](#scriptable-objects)
10. [Settings & Repository](#settings--repository)
11. [Icons](#icons)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Traits (MonoBehaviour)                    │
│  ┌─────────────────────┬────────────────────┬─────────────────┐ │
│  │  RuntimeAttributes  │  RuntimeStats      │ RuntimeStatusEffects│
│  │  ┌───────────────┐  │  ┌──────────────┐  │ ┌────────────────┐ │
│  │  │ RuntimeAttr   │  │  │ RuntimeStat  │  │ │RSEList(RSEff) │ │
│  │  │   Data        │  │  │   Data       │  │ │ ┌──────────┐  │ │
│  │  │ - Value       │  │  │ - Base       │  │ │ │RSE Data  │  │ │
│  │  │ - MinValue    │  │  │ - Value      │  │ │ │- StartTm │  │ │
│  │  │ - MaxValue    │  │  │ - Modifiers  │  │ │ │- Duration│  │ │
│  │  │ - Ratio       │  │  │ - Formula    │  │ │ │- OnStart │  │ │
│  │  └───────────────┘  │  └──────────────┘  │ │ │- OnEnd   │  │ │
│  │                     │                     │ │ │- WhileAct│  │ │
│  │  OverrideAttributes │  OverrideStats      │ │ └──────────┘  │ │
│  └─────────────────────┴────────────────────┴─└────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Class (ScriptableObject)                    │
│  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐│
│  │ AttributeList   │  │ StatList         │  │ (metadata)       ││
│  │ ┌─────────────┐ │  │ ┌──────────────┐ │  │ - Name           ││
│  │ │AttributeItem│ │  │ │ StatItem     │ │  │ - Description    ││
│  │ │ - Attribute │ │  │ │ - Stat       │ │  │ - Sprite         ││
│  │ │ - Start%    │ │  │ │ - Base       │ │  │ - Color          ││
│  │ └─────────────┘ │  │ │ - Formula    │ │  └──────────────────┘│
│  └─────────────────┘  │ └──────────────┘ │                     │
│                       └──────────────────┘                     │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  Reference Assets (ScriptableObjects)                           │
│  ┌───────────┐ ┌──────┐ ┌─────────┐ ┌─────────────┐ ┌───────┐ │
│  │ Attribute │ │ Stat │ │ Formula │ │ StatusEffect│ │ Table │ │
│  └───────────┘ └──────┘ └─────────┘ └─────────────┘ └───────┘ │
└─────────────────────────────────────────────────────────────────┘
```

The Stats package is built around a **hub-and-spoke** architecture:

- **`Traits`** (`Components/Traits.cs`) is the single runtime component attached to any GameObject that needs stats. It owns the three runtime collections and references a `Class`.
- **`Class`** (`ScriptableObjects/Class.cs`) is the blueprint ScriptableObject that defines which Attributes, Stats, and default values an entity has.
- **Reference assets** (`Attribute`, `Stat`, `Formula`, `StatusEffect`, `Table`) are lightweight ScriptableObjects that provide the identity and configuration for each stat element. Multiple `Class` assets can share the same reference assets.

---

## Traits Component

**File:** `Components/Traits.cs`

The `Traits` MonoBehaviour is the main runtime component. It implements `ISerializationCallbackReceiver` to synchronize overrides when the `Class` is changed in the editor.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Class` | `Class` | The Class blueprint that defines this entity's stats |
| `m_OverrideAttributes` | `OverrideAttributes` | Per-attribute overrides (e.g. starting percent) |
| `m_OverrideStats` | `OverrideStats` | Per-stat overrides (e.g. base value) |

### Runtime Properties

| Property | Type | Description |
|----------|------|-------------|
| `Class` | `Class` | The assigned Class asset |
| `RuntimeStats` | `RuntimeStats` | Lazily-initialized runtime stat container |
| `RuntimeAttributes` | `RuntimeAttributes` | Lazily-initialized runtime attribute container |
| `RuntimeStatusEffects` | `RuntimeStatusEffects` | Lazily-initialized runtime status effect container |

### Events

| Event | Signature | Description |
|-------|-----------|-------------|
| `EventChange` | `Action` | Fired when any stat, attribute, or status effect changes |

### Lifecycle

- `Awake()` — Calls all three `RuntimeInit*()` methods to initialize the runtime containers.
- `Update()` — Calls `RuntimeStatusEffects.Update()` each frame to check for expired status effects.
- `ISerializationCallbackReceiver.OnBeforeSerialize()` — Syncs override dictionaries with the current Class definition.

### Static Methods

| Method | Description |
|--------|-------------|
| `SetTraitsWithClass(GameObject, Class)` | Creates a Traits component on a GameObject and initializes it with a Class |

### Initialization Flow

```
Awake()
  ├─ RuntimeInitStats()
  │    └─ new RuntimeStats(traits, overrideStats)
  │         └─ For each StatItem in Class: create RuntimeStatData
  ├─ RuntimeInitAttributes()
  │    └─ new RuntimeAttributes(traits, overrideAttributes)
  │         └─ For each AttributeItem in Class: create RuntimeAttributeData
  └─ RuntimeInitStatusEffects()
       └─ new RuntimeStatusEffects(traits)
```

---

## Class ScriptableObject

**File:** `ScriptableObjects/Class.cs`

Defines the stat profile for a character type (e.g. "Warrior", "Mage", "Goblin").

### Exposed Members

| Member | Type | Description |
|--------|------|-------------|
| `m_Class` | `PropertyGetString` | Name of the class |
| `m_Description` | `PropertyGetString` | Description |
| `m_Sprite` | `PropertyGetSprite` | Class icon |
| `m_Color` | `PropertyGetColor` | Class color |
| `m_Attributes` | `AttributeList` | List of AttributeItem entries |
| `m_Stats` | `StatList` | List of StatItem entries |

### Public Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `GetName(Args)` | `string` | Class name |
| `GetDescription(Args)` | `string` | Class description |
| `GetSprite(Args)` | `Sprite` | Class icon |
| `GetColor(Args)` | `Color` | Class color |
| `GetAttribute(int)` | `AttributeItem` | Attribute at index |
| `GetStat(int)` | `StatItem` | Stat at index |

---

## Core Data Flow

```
Stat Data Flow:
  Base (double) ──► Formula (if exists) ──► Modifiers ──► Value
                      │                        │
                      ▼                        ▼
              source.base[name]          Constant (+C)
              source.stat[name]          Percent (*1+P)
              source.attr[name]
              target.base[name]
              target.stat[name]
              target.attr[name]

Attribute Data Flow:
  MinValue ──► Clamp(value) ──► MaxValue (linked to a Stat)
                                      │
                                      ▼
                              RuntimeStat.Value (dynamic cap)

Status Effect Data Flow:
  Add(SE) ──► RuntimeStatusEffectList
                ├─ Check maxStack
                ├─ Create RuntimeStatusEffectData
                │    ├─ RunOnStart() ──► m_OnStart instructions
                │    ├─ RunWhileActive() ──► m_WhileActive instructions
                │    └─ Update() ──► check duration expiry
                └─ On expiry/remove ──► RunOnEnd()
```

---

## Event System

### Traits Level
- `Traits.EventChange` — Fired for ANY change (stat, attribute, or status effect)

### RuntimeStats Level
- `RuntimeStats.EventChange` — `Action<IdString>` — Fired when any stat changes, passes the stat ID

### RuntimeStatData Level
- `RuntimeStatData.EventChange` — `Action<IdString, double>` — Fired on value change, passes stat ID and delta

### RuntimeAttributes Level
- `RuntimeAttributes.EventChange` — `Action<IdString>` — Fired when any attribute changes

### RuntimeAttributeData Level
- `RuntimeAttributeData.EventChange` — `Action<IdString, double>` — Fired on value change, passes attribute ID and delta

### RuntimeStatusEffects Level
- `RuntimeStatusEffects.EventChange` — `Action<IdString>` — Fired when any status effect is added/removed

### RuntimeStatusEffectList Level
- `EventChange` — `Action<IdString>`
- `EventAdd` — `Action<IdString>`
- `EventRemove` — `Action<IdString>`

### VisualScripting Event Wiring

```
EventStatsAttributeChange     ─── subscribes to Traits.EventChange
EventStatsStatusEffectChange  ─── subscribes to RuntimeStatusEffects.EventChange
EventStatsStatusEffectAssign  ─── subscribes to RuntimeStatusEffects.EventChange
```

---

## Serialization & Memory System

The package uses GameCreator's `Memory` and `Token` system for save/load.

| Memory Class | Token Class | Data Saved |
|-------------|-------------|------------|
| `MemoryTraits` | `TokenTraits` | Delegates to all three below |
| `MemoryAttributes` | `TokenAttributes` | Each attribute's current `Value` (hash + double) |
| `MemoryStats` | `TokenStats` | Each stat's `Base` value (hash + double) |
| `MemoryStatusEffects` | `TokenStatusEffects` | Each active SE's stack with `timeElapsed` per stack (hash + float[]) |

Status Effect persistence respects `StatusEffect.Save` property — only effects with `Save == true` are restored.

---

## Modifier System Architecture

```
RuntimeStatData
  └─ Modifiers (internal)
       ├─ ModifierList m_Percentages  ──► sum of all percentage modifiers
       └─ ModifierList m_Constants    ──► sum of all constant modifiers

Calculation: final = (baseOrFormulaResult * (1 + sumPercentages)) + sumConstants
```

### Classes

| Class | Description |
|-------|-------------|
| `ModifierType` | Enum: `Constant = 0`, `Percent = 1` |
| `Modifier` | Struct: `{ int statID, double value }` |
| `ModifierList` | Internal list of `Modifier` with a running sum |
| `Modifiers` | Wraps two `ModifierList`s (percentages + constants) with `Calculate(double)` |

### RuntimeStatData Modifier API

| Method | Description |
|--------|-------------|
| `AddModifier(ModifierType, double)` | Adds a constant or percentage modifier |
| `RemoveModifier(ModifierType, double)` | Removes a modifier (searches by value) |
| `ClearModifiers()` | Removes all modifiers |

---

## Enums

### `StatusEffectType` (`Enums/StatusEffectType.cs`)

```csharp
public enum StatusEffectType
{
    Positive = 1,  // 0x001
    Negative = 2,  // 0x010
    Neutral  = 4   // 0x100
}

[Flags]
public enum StatusEffectTypeMask
{
    Positive = StatusEffectType.Positive,  // 0x001
    Negative = StatusEffectType.Negative,  // 0x010
    Neutral  = StatusEffectType.Neutral    // 0x100
}
```

### `ModifierType` (`Classes/Modifiers/ModifierType.cs`)

```csharp
public enum ModifierType
{
    Constant = 0,
    Percent  = 1
}
```

---

## Scriptable Objects

| Asset | File | CreateAssetMenu | Description |
|-------|------|-----------------|-------------|
| `Class` | `ScriptableObjects/Class.cs` | `Game Creator/Stats/Class` | Blueprint defining a set of attributes, stats, and metadata |
| `Attribute` | `ScriptableObjects/Attribute.cs` | `Game Creator/Stats/Attribute` | A single attribute definition (HP, Mana, etc.) |
| `Stat` | `ScriptableObjects/Stat.cs` | `Game Creator/Stats/Stat` | A single stat definition (Strength, etc.) |
| `Formula` | `ScriptableObjects/Formula.cs` | `Game Creator/Stats/Formula` | A math expression that computes a stat value |
| `StatusEffect` | `ScriptableObjects/StatusEffect.cs` | `Game Creator/Stats/Status Effect` | A status effect (buff/debuff) definition |
| `Table` | `ScriptableObjects/Table.cs` | `Game Creator/Stats/Table` | Experience/level progression table |

---

## Settings & Repository

### `StatsRepository` (`Settings/StatsRepository.cs`)

Singleton repository (`TRepository<StatsRepository>`) with ID `"stats.general"`.

| Field | Type | Description |
|-------|------|-------------|
| `m_StatusEffects` | `StatusEffects` | Registry of all StatusEffect assets in the project |

### `StatsSettings` (`Settings/StatsSettings.cs`)

Asset repository wrapper that auto-populates the StatusEffects list from `AssetDatabase` on editor enable.

### `StatusEffects` (`Settings/Classes/StatusEffects.cs`)

Runtime lookup table for StatusEffect assets.

| Method | Description |
|--------|-------------|
| `Find(int statusEffectHash)` | Finds a StatusEffect by its ID hash |
| `SetList(StatusEffect[])` | Sets the internal array (used by editor) |

---

## Icons

The `Icons/` folder provides `IIcon` implementations used by UI and editor scripts.

| Class | File | Associated Asset |
|-------|------|-----------------|
| `IconAttr` | `Icons/IconAttr.cs` | Attribute |
| `IconClass` | `Icons/IconClass.cs` | Class |
| `IconFormula` | `Icons/IconFormula.cs` | Formula |
| `IconStat` | `Icons/IconStat.cs` | Stat |
| `IconStatusEffect` | `Icons/IconStatusEffect.cs` | Status Effect |
| `IconTable` | `Icons/IconTable.cs` | Table |
| `IconTraits` | `Icons/IconTraits.cs` | Traits |
