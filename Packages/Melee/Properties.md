# Property Get/Set Types

---

## 1. Skill Properties

### Field Wrappers

#### `PropertyGetSkill`
```csharp
[Serializable]
public class PropertyGetSkill : TPropertyGet<PropertyTypeGetSkill, Skill>
```
Default type: `GetSkillInstance`.

#### `PropertySetSkill`
```csharp
[Serializable]
public class PropertySetSkill : TPropertySet<PropertyTypeSetSkill, Skill>
```
Default type: `SetSkillNone`.

### Base Types

#### `PropertyTypeGetSkill`
```csharp
public abstract class PropertyTypeGetSkill : TPropertyTypeGet<Skill>
```

#### `PropertyTypeSetSkill`
```csharp
public abstract class PropertyTypeSetSkill : TPropertyTypeSet<Skill>
```

### Getter Implementations

| Type | Category | Description |
|------|----------|-------------|
| `GetSkillInstance` | `Skill` | Direct reference to a Skill asset |
| `GetSkillGlobalList` | `Variables/Global List Variable` | Skill from a Global List Variable |
| `GetSkillGlobalName` | `Variables/Global Name Variable` | Skill from a Global Name Variable |
| `GetSkillLocalList` | `Variables/Local List Variable` | Skill from a Local List Variable |
| `GetSkillLocalName` | `Variables/Local Name Variable` | Skill from a Local Name Variable |

All use `ValueSkill.TYPE_ID` for variable type checking.

### Setter Implementations

| Type | Category | Description |
|------|----------|-------------|
| `SetSkillNone` | `None` | Discards the value (no-op) |
| `SetSkillGlobalList` | `Variables/Global List Variable` | Stores to a Global List Variable |
| `SetSkillGlobalName` | `Variables/Global Name Variable` | Stores to a Global Name Variable |
| `SetSkillLocalList` | `Variables/Local List Variable` | Stores to a Local List Variable |
| `SetSkillLocalName` | `Variables/Local Name Variable` | Stores to a Local Name Variable |

---

## 2. Shield Properties

All Shield getters use `PropertyTypeGetShield` / `PropertyGetShield` (part of the GameCreator Characters/Runtime assembly).

| Type | Category | Description |
|------|----------|-------------|
| `GetShieldMeleeInstance` | `Melee Shield` | Direct reference to a Shield asset |
| `GetShieldMeleeCurrentWeapon` | `Melee/Current Melee Weapon` | Returns the Shield from the character's equipped melee weapon |
| `GetShieldGlobalList` | `Variables/Global List Variable` | Shield from a Global List Variable |
| `GetShieldGlobalName` | `Variables/Global Name Variable` | Shield from a Global Name Variable |
| `GetShieldLocalList` | `Variables/Local List Variable` | Shield from a Local List Variable |
| `GetShieldLocalName` | `Variables/Local Name Variable` | Shield from a Local Name Variable |

---

## 3. Weapon Properties

All weapon getters use `PropertyTypeGetWeapon` / `PropertyGetWeapon` (Characters assembly).

| Type | Category | Description |
|------|----------|-------------|
| `GetWeaponMeleeInstance` | `Melee/Melee Weapon` | Direct reference to a MeleeWeapon asset |
| `GetWeaponMeleeCharacter` | `Melee/Current Equipped` | Returns the first MeleeWeapon equipped by the character |
| `GetMeleeWeaponGlobalList` | `Variables/Global List Variable` | MeleeWeapon from a Global List Variable |
| `GetMeleeWeaponGlobalName` | `Variables/Global Name Variable` | MeleeWeapon from a Global Name Variable |
| `GetMeleeWeaponLocalList` | `Variables/Local List Variable` | MeleeWeapon from a Local List Variable |
| `GetMeleeWeaponLocalName` | `Variables/Local Name Variable` | MeleeWeapon from a Local Name Variable |

Weapon setters:

| Type | Category | Description |
|------|----------|-------------|
| `SetMeleeWeaponGlobalList` | `Variables/Global List Variable` | Stores to Global List |
| `SetMeleeWeaponGlobalName` | `Variables/Global Name Variable` | Stores to Global Name |
| `SetMeleeWeaponLocalList` | `Variables/Local List Variable` | Stores to Local List |
| `SetMeleeWeaponLocalName` | `Variables/Local Name Variable` | Stores to Local Name |

---

## 4. Melee-specific Property Types

### GetBool

#### `GetBoolMeleeIsBlocking`
- **Title:** Is Blocking
- **Category:** `Melee/Is Blocking`
- **Description:** Returns `true` if the specified Character is blocking melee attacks
- **Source:** `Properties/Types/Get/Bool/GetBoolMeleeIsBlocking.cs`
```csharp
public override bool Get(Args args) {
    Character character = this.m_Character.Get<Character>(args);
    return character != null && character.Combat.Block.IsBlocking;
}
```

### GetDirection

#### `GetDirectionMeleeCharacterTarget`
- **Title:** Character Target
- **Category:** `Melee/Character Target`
- **Description:** Returns a vector from the character to the midpoint between character and its primary combat target
- **Parameter:** `m_Ratio` [0..1] — lerp ratio toward target position
```csharp
Vector3.Lerp(currentPosition, targetPosition, this.m_Ratio) - currentPosition
```

#### `GetDirectionMeleeLastHit`
- **Title:** Last Hit Direction
- **Category:** `Melee/Last Hit Direction`
- **Description:** Returns `Skill.LastHitDirection`

### GetPosition

#### `GetPositionMeleeLastHit`
- **Title:** Last Hit Position
- **Category:** `Melee/Last Hit Position`
- **Description:** Returns `Skill.LastHitPosition`

### GetLocation

#### `GetLocationMeleeSelfToTarget`
- **Title:** Self to Target Location
- **Category:** `Melee/Self to Target Location`
- **Description:** Location (position + rotation) of Self looking toward Target
- **Base:** `TGetLocationTrackLocation` (tracks from → to, with forward rotation)

#### `GetLocationMeleeTargetToSelf`
- **Title:** Target to Self Location
- **Category:** `Melee/Target to Self Location`
- **Description:** Location of Target looking toward Self
