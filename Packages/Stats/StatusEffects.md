# Status Effect System

**Namespace:** `GameCreator.Runtime.Stats`

## Overview

Status Effects are temporary or permanent modifiers applied to a character. They support stacking, duration, VisualScripting instruction triggers (OnStart, WhileActive, OnEnd), and save/load.

```
StatusEffect ScriptableObject
  ├─ ID (SaveUniqueID)
  ├─ StatusEffectData
  │    ├─ Type (Positive/Negative/Neutral)
  │    ├─ MaxStack (PropertyGetInteger)
  │    ├─ HasDuration (bool)
  │    ├─ IsHidden (bool)
  │    └─ Duration (PropertyGetDecimal)
  ├─ StatusEffectInfo (TInfo)
  ├─ m_OnStart (RunInstructionsList)
  ├─ m_OnEnd (RunInstructionsList)
  └─ m_WhileActive (RunInstructionsList)
```

---

## StatusEffect ScriptableObject

**File:** `ScriptableObjects/StatusEffect.cs`

| Property | Type | Description |
|----------|------|-------------|
| `ID` | `IdString` | Unique identifier from `SaveUniqueID` |
| `Color` | `Color` | Display color |
| `Type` | `StatusEffectType` | Positive, Negative, or Neutral |
| `Save` | `bool` | Whether this effect persists through save/load |
| `HasDuration` | `bool` | Whether the effect expires |
| `IsHidden` | `bool` | Hidden from UI display |
| `LastAdded` | `StatusEffect` | Static — set before OnStart runs |
| `LastRemoved` | `StatusEffect` | Static — set before OnEnd runs |

**Methods:**

| Method | Description |
|--------|-------------|
| `GetAcronym(Args)` | Acronym string |
| `GetName(Args)` | Display name |
| `GetDescription(Args)` | Description |
| `GetIcon(Args)` | Icon sprite |
| `GetDuration(Args)` | Duration in seconds (-1 if no duration) |
| `GetMaxStack(Args)` | Maximum stack count |
| `RunOnStart(Args, RunnerConfig)` | Executes the OnStart instruction list |
| `RunOnEnd(Args, RunnerConfig)` | Executes the OnEnd instruction list |
| `RunWhileActive(Args, RunnerConfig)` | Executes the WhileActive instruction list |

### Instruction Lists

| List | When Executed |
|------|---------------|
| `m_OnStart` | Immediately after the effect is applied |
| `m_WhileActive` | Repeatedly while the effect is active (each instruction run completes before the next tick) |
| `m_OnEnd` | When the effect expires or is removed |

The `WhileActive` loop uses `ICancellable` to stop when the effect ends.

---

## StatusEffectData

**File:** `Classes/Data/StatusEffectData.cs`

| Field | Type | Description |
|-------|------|-------------|
| `m_Type` | `StatusEffectType` | Positive, Negative, Neutral |
| `m_MaxStack` | `PropertyGetInteger` | Maximum simultaneous stacks |
| `m_HasDuration` | `bool` | Whether effect expires after a duration |
| `m_IsHidden` | `bool` | Hidden from UI lists |
| `m_Duration` | `PropertyGetDecimal` | Duration in seconds |

**Methods:** `GetDuration(Args)`, `GetMaxStack(Args)`

---

## StatusEffectInfo

**File:** `Classes/Info/StatusEffectInfo.cs`

Extends `TInfo` — defaults: Acronym `"SE"`, Name `"Status Effect Name"`, Description `"Description..."`.

---

## RuntimeStatusEffectValue

**File:** `Classes/Traits/StatusEffects/RuntimeStatusEffectValue.cs`

A value snapshot of an active status effect stack.

| Property | Type | Description |
|----------|------|-------------|
| `TimeElapsed` | `float` | Seconds since this stack was applied |
| `TimeRemaining` | `float` | Seconds remaining (-1 if no duration) |
| `HasDuration` | `bool` | `TimeRemaining >= 0` |
| `GetDuration` | `float` | `TimeElapsed + TimeRemaining` |
| `Progress` | `float` | `TimeElapsed / Duration` (0..1) |

---

## RuntimeStatusEffectData

**File:** `Classes/Traits/StatusEffects/RuntimeStatusEffectData.cs`

Internal class managing a single stack instance.

| Property | Type | Description |
|----------|------|-------------|
| `IsCancelled` | `bool` | Implements `ICancellable` |

**Lifecycle:**

```
Constructor(traits, statusEffect, elapsedTime)
  ├─ Record start time
  ├─ RunOnStart()         ─► async, sets StatusEffect.LastAdded
  └─ RunWhileActive()     ─► async loop, cancellable

Update()
  └─ If HasDuration && time > startTime + duration → return true (expired)

Stop()
  ├─ IsCancelled = true
  └─ RunOnEnd()           ─► async, sets StatusEffect.LastRemoved
```

---

## RuntimeStatusEffectList

**File:** `Classes/Traits/StatusEffects/RuntimeStatusEffectList.cs`

Manages all stacks of a single StatusEffect type.

| Property | Type | Description |
|----------|------|-------------|
| `Count` | `int` | Current number of active stacks |
| `ID` | `IdString` | Status effect ID |
| `StatusEffect` | `StatusEffect` | The asset reference |

**Events:** `EventChange`, `EventAdd`, `EventRemove` — all `Action<IdString>`

**Methods:**

| Method | Description |
|--------|-------------|
| `Update()` | Checks each stack for expiry; removes expired ones |
| `Add(float timeElapsed)` | Adds a new stack. If at max, removes the oldest first |
| `Remove(int amount)` | Removes the oldest N stacks |
| `RemoveByType(int maskType)` | Removes all stacks if the effect type matches the mask |
| `GetValueAt(int index)` | Gets `RuntimeStatusEffectValue` at stack index |

---

## RuntimeStatusEffects

**File:** `Classes/Traits/StatusEffects/RuntimeStatusEffects.cs`

Collection managing all active status effect types on a Traits component.

| Property | Type | Description |
|----------|------|-------------|
| `Count` | `int` | Number of unique status effect types active |

**Event:** `EventChange` — `Action<IdString>`

**Methods:**

| Method | Description |
|--------|-------------|
| `Update()` | Calls `Update()` on each `RuntimeStatusEffectList` (called from `Traits.Update()`) |
| `Add(StatusEffect, float timeElapsed)` | Adds a status effect |
| `Remove(StatusEffect, int amount)` | Removes N stacks |
| `ClearByType(StatusEffectTypeMask)` | Removes all effects matching the type mask |
| `GetActiveList()` | Returns `List<IdString>` of all active effect IDs |
| `GetActiveStatusEffect(IdString)` | Returns the `StatusEffect` asset for an active effect |
| `GetActiveStackCount(IdString)` | Returns the number of active stacks |
| `GetActiveAt(IdString, int)` | Returns `RuntimeStatusEffectValue` at stack index |

---

## StatusEffectOrAny Comparer

**File:** `Classes/Comparers/StatusEffectOrAny.cs`

Used in VisualScripting conditions to allow matching "any" status effect or a specific one.

| Property | Type | Description |
|----------|------|-------------|
| `Any` | `bool` | True if matching any status effect |
| `Match(IdString, Args)` | `bool` | Returns true if matching any or the specific effect |

---

## Value Type for Variables

**File:** `Classes/Values/ValueStatusEffect.cs`

`ValueStatusEffect` extends `TValue`. Type ID: `"status-effect"`.

---

## Memory

**File:** `Classes/Memories/MemoryStatusEffects.cs`

Saves all active status effects. For each type, saves the `timeElapsed` per stack.

On restore, looks up the StatusEffect from `StatsRepository.StatusEffects.Find(hash)` and only restores if `StatusEffect.Save == true`.
