# Property Get/Set Types

**Namespace:** `GameCreator.Runtime.Stats`

## Overview

The Stats package provides a full set of polymorphic **Property** types for use in Game Creator's inspector fields, VisualScripting, and the Variable system. These follow the standard `TPropertyGet<T, TAsset>` / `TPropertySet<T, TAsset>` pattern.

---

## Property Fields

Property fields are serializable inspector wrappers that hold a polymorphic `PropertyTypeGet*` or `PropertyTypeSet*` reference with a default implementation.

### Get Properties

| Field Class | File | Default Type | Value Type |
|-------------|------|-------------|------------|
| `PropertyGetAttribute` | `Fields/Get/PropertyGetAttribute.cs` | `GetAttributeInstance` | `Attribute` |
| `PropertyGetStat` | `Fields/Get/PropertyGetStat.cs` | `GetStatInstance` | `Stat` |
| `PropertyGetStatusEffect` | `Fields/Get/PropertyGetStatusEffect.cs` | `GetStatusEffectInstance` | `StatusEffect` |

```csharp
// Example usage in VisualScripting:
[SerializeField] private PropertyGetAttribute m_Attribute = new PropertyGetAttribute();
// At runtime:
Attribute attr = this.m_Attribute.Get(args);
```

### Set Properties

| Field Class | File | Default Type | Value Type |
|-------------|------|-------------|------------|
| `PropertySetAttribute` | `Fields/Set/PropertySetAttribute.cs` | `SetAttributeNone` | `Attribute` |
| `PropertySetStat` | `Fields/Set/PropertySetStat.cs` | `SetStatNone` | `Stat` |
| `PropertySetStatusEffect` | `Fields/Set/PropertySetStatusEffect.cs` | `SetStatusEffectNone` | `StatusEffect` |

```csharp
[SerializeField] private PropertySetStat m_To = SetStatNone.Create;
// At runtime:
this.m_To.Set(stat, args);
```

---

## Base Types

### PropertyTypeGetAttribute

**Source:** `Properties/Types/Get/Base/PropertyTypeGetAttribute.cs`

Abstract base for all `Attribute` getter types. Extends `TPropertyTypeGet<Attribute>`.

### PropertyTypeGetStat

**Source:** `Properties/Types/Get/Base/PropertyTypeGetStat.cs`

Abstract base for all `Stat` getter types.

### PropertyTypeGetFormula

**Source:** `Properties/Types/Get/Base/PropertyTypeGetFormula.cs`

Abstract base for all `Formula` getter types.

### PropertyTypeGetStatusEffect

**Source:** `Properties/Types/Get/Base/PropertyTypeGetStatusEffect.cs`

Abstract base for all `StatusEffect` getter types.

### PropertyTypeSetAttribute

**Source:** `Properties/Types/Set/Base/PropertyTypeSetAttribute.cs`

Abstract base for all `Attribute` setter types. Extends `TPropertyTypeSet<Attribute>`.

### PropertyTypeSetStat

**Source:** `Properties/Types/Set/Base/PropertyTypeSetStat.cs`

Abstract base for all `Stat` setter types.

### PropertyTypeSetFormula

**Source:** `Properties/Types/Set/Base/PropertyTypeSetFormula.cs`

Abstract base for all `Formula` setter types.

### PropertyTypeSetStatusEffect

**Source:** `Properties/Types/Set/Base/PropertyTypeSetStatusEffect.cs`

Abstract base for all `StatusEffect` setter types.

---

## Getter Implementations

### Attribute Getters

All extend `PropertyTypeGetAttribute`.

| Class | File | Description |
|-------|------|-------------|
| `GetAttributeGlobalList` | `Get/Attribute/GetAttributeGlobalList.cs` | Pick from a Global List Variables attribute value |
| `GetAttributeGlobalName` | `Get/Attribute/GetAttributeGlobalName.cs` | Pick from a Global Name Variables attribute value |
| `GetAttributeLocalList` | `Get/Attribute/GetAttributeLocalList.cs` | Pick from a Local List Variables attribute value |
| `GetAttributeLocalName` | `Get/Attribute/GetAttributeLocalName.cs` | Pick from a Local Name Variables attribute value |
| `GetAttributeInstance` | `Get/Attribute/GetAttributeInstance.cs` | Direct reference to an Attribute asset |

### Stat Getters

All extend `PropertyTypeGetStat`.

| Class | File | Description |
|-------|------|-------------|
| `GetStatGlobalList` | `Get/Stat/GetStatGlobalList.cs` | Pick from a Global List Variable |
| `GetStatGlobalName` | `Get/Stat/GetStatGlobalName.cs` | Pick from a Global Name Variable |
| `GetStatLocalList` | `Get/Stat/GetStatLocalList.cs` | Pick from a Local List Variable |
| `GetStatLocalName` | `Get/Stat/GetStatLocalName.cs` | Pick from a Local Name Variable |
| `GetStatInstance` | `Get/Stat/GetStatInstance.cs` | Direct reference |

### StatusEffect Getters

All extend `PropertyTypeGetStatusEffect`.

| Class | File | Description |
|-------|------|-------------|
| `GetStatusEffectGlobalList` | `Get/StatusEffect/GetStatusEffectGlobalList.cs` | From Global List Variable |
| `GetStatusEffectGlobalName` | `Get/StatusEffect/GetStatusEffectGlobalName.cs` | From Global Name Variable |
| `GetStatusEffectLocalList` | `Get/StatusEffect/GetStatusEffectLocalList.cs` | From Local List Variable |
| `GetStatusEffectLocalName` | `Get/StatusEffect/GetStatusEffectLocalName.cs` | From Local Name Variable |
| `GetStatusEffectInstance` | `Get/StatusEffect/GetStatusEffectInstance.cs` | Direct reference |

### Formula Getters

All extend `PropertyTypeGetFormula`.

| Class | File | Description |
|-------|------|-------------|
| `GetFormulaGlobalList` | `Get/Formula/GetFormulaGlobalList.cs` | From Global List Variable |
| `GetFormulaGlobalName` | `Get/Formula/GetFormulaGlobalName.cs` | From Global Name Variable |
| `GetFormulaLocalList` | `Get/Formula/GetFormulaLocalList.cs` | From Local List Variable |
| `GetFormulaLocalName` | `Get/Formula/GetFormulaLocalName.cs` | From Local Name Variable |
| `GetFormulaInstance` | `Get/Formula/GetFormulaInstance.cs` | Direct reference |

---

## Value-Based Getters (Returning `double`)

These extend `PropertyTypeGetDecimal` and return computed/referenced values.

### Decimal Getters

| Class | File | Returns |
|-------|------|---------|
| `GetDecimalAttributeValue` | `Get/Decimal/GetDecimalAttributeValue.cs` | `RuntimeAttributeData.Value` |
| `GetDecimalStatValue` | `Get/Decimal/GetDecimalStatValue.cs` | `RuntimeStatData.Value` |
| `GetDecimalStatBase` | `Get/Decimal/GetDecimalStatBase.cs` | `RuntimeStatData.Base` |

### String Getters

| Class | File | Returns |
|-------|------|---------|
| `GetStringAttributeDescription` | `Get/String/GetStringAttributeDescription.cs` | Attribute description |
| `GetStringAttributeName` | `Get/String/GetStringAttributeName.cs` | Attribute name |
| `GetStringStatDescription` | `Get/String/GetStringStatDescription.cs` | Stat description |
| `GetStringStatName` | `Get/String/GetStringStatName.cs` | Stat name |
| `GetStringStatusEffectDescription` | `Get/String/GetStringStatusEffectDescription.cs` | StatusEffect description |
| `GetStringStatusEffectName` | `Get/String/GetStringStatusEffectName.cs` | StatusEffect name |

### Sprite Getters

| Class | File | Returns |
|-------|------|---------|
| `GetSpriteAttributeIcon` | `Get/Sprite/GetSpriteAttributeIcon.cs` | Attribute icon |
| `GetSpriteStatIcon` | `Get/Sprite/GetSpriteStatIcon.cs` | Stat icon |
| `GetSpriteStatusEffectIcon` | `Get/Sprite/GetSpriteStatusEffectIcon.cs` | StatusEffect icon |

### Color Getters

| Class | File | Returns |
|-------|------|---------|
| `GetColorAttributeColor` | `Get/Color/GetColorAttributeColor.cs` | Attribute color |
| `GetColorStatColor` | `Get/Color/GetColorStatColor.cs` | Stat color |
| `GetColorStatusEffectColor` | `Get/Color/GetColorStatusEffectColor.cs` | StatusEffect color |

---

## Setter Implementations

### Attribute Setters

All extend `PropertyTypeSetAttribute`.

| Class | File | Description |
|-------|------|-------------|
| `SetAttributeGlobalList` | `Set/Attribute/SetAttributeGlobalList.cs` | Store in Global List Variable |
| `SetAttributeGlobalName` | `Set/Attribute/SetAttributeGlobalName.cs` | Store in Global Name Variable |
| `SetAttributeLocalList` | `Set/Attribute/SetAttributeLocalList.cs` | Store in Local List Variable |
| `SetAttributeLocalName` | `Set/Attribute/SetAttributeLocalName.cs` | Store in Local Name Variable |
| `SetAttributeNone` | `Set/Attribute/SetAttributeNone.cs` | Discard (no-op) |

### Stat Setters

All extend `PropertyTypeSetStat`.

| Class | File | Description |
|-------|------|-------------|
| `SetStatGlobalList` | `Set/Stat/SetStatGlobalList.cs` | Store in Global List Variable |
| `SetStatGlobalName` | `Set/Stat/SetStatGlobalName.cs` | Store in Global Name Variable |
| `SetStatLocalList` | `Set/Stat/SetStatLocalList.cs` | Store in Local List Variable |
| `SetStatLocalName` | `Set/Stat/SetStatLocalName.cs` | Store in Local Name Variable |
| `SetStatNone` | `Set/Stat/SetStatNone.cs` | Discard |

### StatusEffect Setters

All extend `PropertyTypeSetStatusEffect`.

| Class | File | Description |
|-------|------|-------------|
| `SetStatusEffectGlobalList` | `Set/StatusEffect/SetStatusEffectGlobalList.cs` | Store in Global List Variable |
| `SetStatusEffectGlobalName` | `Set/StatusEffect/SetStatusEffectGlobalName.cs` | Store in Global Name Variable |
| `SetStatusEffectLocalList` | `Set/StatusEffect/SetStatusEffectLocalList.cs` | Store in Local List Variable |
| `SetStatusEffectLocalName` | `Set/StatusEffect/SetStatusEffectLocalName.cs` | Store in Local Name Variable |
| `SetStatusEffectNone` | `Set/StatusEffect/SetStatusEffectNone.cs` | Discard |

### Formula Setters

All extend `PropertyTypeSetFormula`.

| Class | File | Description |
|-------|------|-------------|
| `SetFormulaGlobalList` | `Set/Formula/SetFormulaGlobalList.cs` | Store in Global List Variable |
| `SetFormulaGlobalName` | `Set/Formula/SetFormulaGlobalName.cs` | Store in Global Name Variable |
| `SetFormulaLocalList` | `Set/Formula/SetFormulaLocalList.cs` | Store in Local List Variable |
| `SetFormulaLocalName` | `Set/Formula/SetFormulaLocalName.cs` | Store in Local Name Variable |
| `SetFormulaNone` | `Set/Formula/SetFormulaNone.cs` | Discard |

### Number Setters (Modify Runtime Values)

| Class | File | Description |
|-------|------|-------------|
| `SetNumberAttribute` | `Set/Numbers/SetNumberAttribute.cs` | Sets `RuntimeAttributeData.Value` on a target |
| `SetNumberStatBase` | `Set/Numbers/SetNumberStatBase.cs` | Sets `RuntimeStatData.Base` on a target |

---

## Value Types for Variables

These `TValue` implementations allow storing Stats package assets in Game Creator's Variable system.

| Class | File | Type ID |
|-------|------|---------|
| `ValueAttribute` | `Values/ValueAttribute.cs` | `"attribute"` |
| `ValueStat` | `Values/ValueStat.cs` | `"stat"` |
| `ValueFormula` | `Values/ValueFormula.cs` | `"formula"` |
| `ValueStatusEffect` | `Values/ValueStatusEffect.cs` | `"status-effect"` |

Each implements `TValue` with serialization and registration for both runtime and editor.
