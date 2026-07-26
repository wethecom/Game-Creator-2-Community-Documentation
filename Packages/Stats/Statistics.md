# Stat System & Tables

**Namespace:** `GameCreator.Runtime.Stats`

## Overview

Stats represent numeric properties of a character (e.g., Strength, Intelligence, Level). Each stat has a `Base` value that can be processed through a `Formula` and then modified by runtime `Modifiers` to produce the final `Value`.

```
Stat ScriptableObject
  ├─ ID (IdString)
  ├─ StatData
  │    ├─ Base (double)
  │    └─ Formula (Formula — nullable)
  └─ StatInfo (TInfo)
       ├─ Name, Acronym, Description (PropertyGetString)
       ├─ Icon (PropertyGetSprite)
       └─ Color (Color)
```

---

## Stat ScriptableObject

**File:** `ScriptableObjects/Stat.cs`

| Property | Type | Description |
|----------|------|-------------|
| `ID` | `IdString` | Unique identifier |
| `Color` | `Color` | Display color |
| `Value` | `double` | Shorthand for `m_Data.Base` |
| `Formula` | `Formula` | Optional formula to compute stat value from other stats/attributes |

**Methods:** `GetAcronym(Args)`, `GetName(Args)`, `GetDescription(Args)`, `GetIcon(Args)`

---

## StatData

**File:** `Classes/Data/StatData.cs`

| Field | Type | Description |
|-------|------|-------------|
| `m_Base` | `double` | Base/unprocessed value |
| `m_Formula` | `Formula` | Optional formula override |

---

## StatInfo

**File:** `Classes/Info/StatInfo.cs`

Extends `TInfo` — defaults: Acronym `"STA"`, Name `"Stat Name"`, Description `"Description..."`.

---

## StatItem

**File:** `Classes/Lists/StatItem.cs`

Polymorphic item used inside `Class` to define a stat instance.

| Property | Type | Description |
|----------|------|-------------|
| `IsHidden` | `bool` | Hidden in override UI |
| `Stat` | `Stat` | The stat asset reference |
| `Base` | `double` | From `m_ChangeBase` if enabled, else `Stat.Value` |
| `Formula` | `Formula` | From `m_ChangeFormula` if enabled, else `Stat.Formula` |
| `Title` | `string` | Display name (humanized ID) |

**Serialized:** `m_IsHidden`, `m_Stat`, `m_ChangeBase` (`EnablerDouble`), `m_ChangeFormula` (`EnablerFormula`)

---

## StatList

**File:** `Classes/Lists/StatList.cs`

```csharp
public class StatList : TPolymorphicList<StatItem>
```

---

## RuntimeStatData

**File:** `Classes/Traits/Stats/RuntimeStatData.cs`

The live runtime instance of a stat.

| Property | Type | Description |
|----------|------|-------------|
| `Base` | `double` | Unprocessed value (setter fires `EventChange`) |
| `Value` | `double` | Base processed through formula, then modifiers applied |
| `ModifiersValue` | `double` | The net contribution of all modifiers (`Value - formulaResult`) |
| `HasModifiers` | `bool` | True if any modifiers are active |

**Event:** `EventChange` — `Action<IdString, double>` (stat ID + delta of Value)

### Value Computation

```
Value = Modifiers.Calculate(Formula ? Formula.Calculate(self, self) : Base)

Modifiers.Calculate(x):
  x *= (1 + sumPercentages)
  x += sumConstants
  return x
```

### Modifier API

| Method | Description |
|--------|-------------|
| `AddModifier(ModifierType, double)` | Add constant or percentage modifier |
| `RemoveModifier(ModifierType, double)` | Remove matching modifier |
| `ClearModifiers()` | Remove all modifiers |

---

## RuntimeStats

**File:** `Classes/Traits/Stats/RuntimeStats.cs`

Collection of all runtime stat instances on a Traits component.

| Property | Type | Description |
|----------|------|-------------|
| `Count` | `int` | Number of stats |
| `LastChange` | `double` | Delta from the last stat change |
| `StatsKeys` | `List<int>` | All stat hashes (internal) |

**Event:** `EventChange` — `Action<IdString>` (stat ID)

**Methods:**

| Method | Description |
|--------|-------------|
| `Get(IdString)` | Get stat by ID (throws if not found) |
| `Get(string)` | Get stat by string ID |
| `Get(int)` | Get stat by hash (internal, null if not found) |
| `ClearModifiers()` | Clear all modifiers on all stats |

---

## Override Classes

### OverrideStats

**File:** `Classes/Traits/Stats/OverrideStats.cs`

Extends `TSerializableDictionary<IdString, OverrideStatData>`.

### OverrideStatData

**File:** `Classes/Traits/Stats/OverrideStatData.cs`

| Property | Type | Description |
|----------|------|-------------|
| `ChangeBase` | `bool` | Whether to override the base value |
| `Base` | `double` | Override base value |

---

## Table System

**Namespace:** `GameCreator.Runtime.Stats`

Tables define experience/level progression curves. A `Table` ScriptableObject wraps an `ITable` implementation.

```
Table ScriptableObject
  └─ TTable (SerializeReference)
       ├─ TableConstantProgression
       ├─ TableLinearProgression
       ├─ TableGeometricProgression
       └─ TableManualProgression
```

### ITable (`Classes/Tables/Shared/ITable.cs`)

```csharp
public interface ITable
{
    int GetLevelForCumulativeExperience(int cumulative);
    int GetCumulativeExperienceForLevel(int level);
    int GetLevelExperienceForLevel(int level);
    int GetLevelExperienceAtCurrentLevel(int cumulative);
    int GetLevelExperienceToNextLevel(int cumulative);
    float GetRatioAtCurrentLevel(int cumulative);
    float GetRatioForNextLevel(int cumulative);
}
```

### TTable (`Classes/Tables/Shared/TTable.cs`)

Abstract base providing default implementations for derived metrics from the two abstract methods:

| Abstract Method | Purpose |
|-----------------|---------|
| `LevelFromCumulative(int cumulative)` | Level given cumulative XP |
| `CumulativeFromLevel(int level)` | Cumulative XP needed for a level |

Convenience methods derive: `GetLevelExperienceAtCurrentLevel`, `GetLevelExperienceToNextLevel`, `GetRatioAtCurrentLevel`, `GetRatioForNextLevel`.

### Table Constant Progression (`Classes/Tables/TableConstantProgression.cs`)

```
Level(n+1) XP = increment (constant)
Cumulative(n) = n * increment - increment
```

Parameters: `m_MaxLevel` (default 99), `m_Increment` (default 50)

### Table Linear Progression (`Classes/Tables/TableLinearProgression.cs`)

```
Level(n+1) XP = Level(n) XP + n * incrementPerLevel
Cumulative(n) = (n² - n) * incrementPerLevel / 2
```

Parameters: `m_MaxLevel` (default 99), `m_IncrementPerLevel` (default 50)

### Table Geometric Progression (`Classes/Tables/TableGeometricProgression.cs`)

```
Level(n+1) XP = Level(n) XP * rate
Cumulative(n) = increment * (rate^n - 1) / (rate - 1) - increment
```

Parameters: `m_MaxLevel` (default 99), `m_Increment` (default 50), `m_Rate` (default 1.05)

### Table Manual Progression (`Classes/Tables/TableManualProgression.cs`)

```
Level(n) XP = increments[n]
```

Parameters: `m_Increments` — `int[99]` array of per-level XP requirements.

Default: `increments[i] = 10 + 5 * i`

### Table ScriptableObject API

**File:** `ScriptableObjects/Table.cs`

| Method | Description |
|--------|-------------|
| `CurrentLevel(int experience)` | Level from cumulative XP |
| `ExperienceForLevel(int level)` | XP needed for a specific level step |
| `CumulativeExperienceForLevel(int level)` | Cumulative XP to reach a level |
| `ExperienceForCurrentLevel(int cumulative)` | XP earned at current level |
| `ExperienceToNextLevel(int cumulative)` | XP remaining to next level |
| `RatioFromCurrentLevel(int experience)` | Progress through current level (0..1) |
| `RatioForNextLevel(int experience)` | Progress remaining (0..1) |

---

## Value Type for Variables

**File:** `Classes/Values/ValueStat.cs`

`ValueStat` extends `TValue` for the Variable system. Type ID: `"stat"`.

---

## Memory

**File:** `Classes/Memories/MemoryStats.cs` / `TokenStats.cs`

Saves each stat's `Base` value. On restore, writes to `RuntimeStatData.Base` (setter triggers recalc).
