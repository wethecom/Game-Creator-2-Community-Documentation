# VisualScripting Integrations

**Namespace:** `GameCreator.Runtime.Stats`

## Overview

The Stats package provides 30+ VisualScripting nodes across three categories: **Conditions**, **Events**, and **Instructions**. These integrate with the Traits component to allow visual authoring of stat-based gameplay logic.

---

## Conditions

All conditions execute synchronously and return `true`/`false`.

### Compare Attribute

**File:** `Conditions/ConditionCompareAttribute.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Traits | `PropertyGetGameObject` | Target with Traits component |
| Attribute | `PropertyGetAttribute` | The attribute to compare |
| Value | `ValueType` | Value/MaxValue/MinValue/Ratio |
| Comparison | `CompareDouble` | Comparison operation |
| Compare To | `PropertyGetDecimal` | Value to compare against |

**Categories:** `Stats/Compare Attribute`

### Compare Stat

**File:** `Conditions/ConditionCompareStat.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Traits | `PropertyGetGameObject` | Target with Traits component |
| Stat | `PropertyGetStat` | The stat to compare |
| Value | `ValueType` | Value/Base |
| Comparison | `CompareDouble` | Comparison operation |
| Compare To | `PropertyGetDecimal` | Value to compare against |

**Categories:** `Stats/Compare Stat`

### Has Status Effect

**File:** `Conditions/ConditionHasStatusEffect.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Status Effect | `PropertyGetStatusEffect` | The status effect to check |
| Min Amount | `int` | Minimum number of stacks required |

Returns true if `stackCount >= minAmount`.

**Categories:** `Stats/Has Status Effect`

### Formula

**File:** `Conditions/ConditionFormula.cs`

Evaluates a `Formula` asset and compares the result against a value.

### Has Modifier

**File:** `Conditions/ConditionHasStatModifier.cs`

Checks if a stat has active modifiers.

### Traits Has Attribute

**File:** `Conditions/ConditionTraitsHasAttribute.cs`

Checks if a Traits component has a specific attribute defined by its Class.

### Traits Has Stat

**File:** `Conditions/ConditionTraitsHasStat.cs`

Checks if a Traits component has a specific stat defined.

### Traits Is Class

**File:** `Conditions/ConditionTraitsIsClass.cs`

Checks if a Traits component uses a specific `Class` asset.

---

## Events

Events are asynchronous and execute an Actions graph when triggered.

### On Attribute Change

**File:** `Events/EventStatsAttributeChange.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| When | `DetectionType` | OnChange / OnIncrease / OnDecrease |
| Attribute | `PropertyGetAttribute` | The attribute to monitor |

**Categories:** `Stats/On Attribute Change`  
**Keywords:** Health, HP, Mana, MP, Stamina

Fires when the specified attribute's value changes. Uses `Traits.EventChange` to detect changes, then compares old vs new value.

### On Stat Change

**File:** `Events/EventStatsStatChange.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Stat | `PropertyGetStat` | The stat to monitor |

**Categories:** `Stats/On Stat Change`

### On Status Effect Change

**File:** `Events/EventStatsStatusEffectChange.cs`

Fires when any status effect on the target is added or removed.

### On Status Effect Assign

**File:** `Events/EventStatsStatusEffectAssign.cs`

Fires when a specific status effect is assigned to the target.

---

## Instructions

Instructions execute synchronously (using `Task`) to modify stats at runtime.

### Add Stat Modifier

**File:** `Instructions/InstructionStatsAddModifier.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Stat | `PropertyGetStat` | Stat to modify |
| Type | `ModifierType` | Constant or Percent |
| Value | `PropertyGetDecimal` | Modifier value |

**Categories:** `Stats/Add Stat Modifier`

### Remove Stat Modifier

**File:** `Instructions/InstructionStatsRemoveModifier.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Stat | `PropertyGetStat` | Stat with the modifier |
| Type | `ModifierType` | Constant or Percent |
| Value | `PropertyGetDecimal` | Modifier value to remove |

**Categories:** `Stats/Remove Stat Modifier`

### Change Attribute

**File:** `Instructions/InstructionStatsChangeAttribute.cs`

Changes an attribute's value by an amount (positive or negative).

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Attribute | `PropertyGetAttribute` | Attribute to change |
| Value | `PropertyGetDecimal` | Amount to change by |

### Set Attribute

**File:** `Instructions/InstructionStatsSetAttribute.cs`

Sets an attribute's value to an exact amount.

### Change Stat

**File:** `Instructions/InstructionStatsChangeStat.cs`

Changes a stat's base value by an amount.

### Set Stat

**File:** `Instructions/InstructionStatsSetStat.cs`

Sets a stat's base value.

### Set Stat Base

**File:** `Instructions/InstructionStatsSetStatBase.cs`

Sets a stat's base value (alias for Set Stat).

### Add Status Effect

**File:** `Instructions/InstructionStatsAddStatusEffect.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Status Effect | `PropertyGetStatusEffect` | The status effect to add |

### Remove Status Effect

**File:** `Instructions/InstructionStatsRemoveStatusEffect.cs`

| Parameter | Type | Description |
|-----------|------|-------------|
| Target | `PropertyGetGameObject` | Target with Traits component |
| Status Effect | `PropertyGetStatusEffect` | The status effect to remove |

### Clear Status Effects

**File:** `Instructions/InstructionStatsClearStatusEffects.cs`

Removes all status effects matching a `StatusEffectTypeMask`.

### Set Class

**File:** `Instructions/InstructionStatsSetClass.cs`

Replaces the Traits component's Class (re-initializes stats and attributes).

### Set Formula

**File:** `Instructions/InstructionStatsSetFormula.cs`

Stores a `Formula` value into a PropertySetFormula target.

### UI Instructions

All in `Instructions/UI/`:

| Instruction | File | Description |
|-------------|------|-------------|
| Change Attribute UI Target | `InstructionStatsUIChangeAttributeUI.cs` | Sets the Target on an `AttributeUI` component |
| Change Attribute UI Attribute | `InstructionStatsUIChangeAttributeUIAttribute.cs` | Sets the Attribute on an `AttributeUI` component |
| Change Stat UI Target | `InstructionStatsUIChangeStatUI.cs` | Sets the Target on a `StatUI` component |
| Change Stat UI Stat | `InstructionStatsUIChangeStatUIStat.cs` | Sets the Stat on a `StatUI` component |
| Change Status Effect List UI | `InstructionStatsUIChangeStatusEffectsListUI.cs` | Sets the Target on a `StatusEffectListUI` component |
