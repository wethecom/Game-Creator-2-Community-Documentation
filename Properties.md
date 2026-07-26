# Properties — How They Work

**Namespaces:**
- `GameCreator.Runtime.Common` (Polymorphism system)
- `GameCreator.Runtime.VisualScripting` (VS-specific property getters)
- `GameCreator.Runtime.Cameras` (Camera property getters)
- `GameCreator.Runtime.Characters` (Character property getters)
- `GameCreator.Runtime.Variables` (Variable property getters)

Properties are GameCreator's unified system for reading and writing values in a generic, inspector-friendly way. Instead of hardcoding `GetComponent<Player>().health`, you use a `PropertyGetDecimal` that can pull from a **variable**, a **reflection field**, a **formula**, a **random range**, a **local/global variable**, etc. — all configured in the Inspector without code.

---

## Architecture

```
┌─────────────────────────────────────────────┐
│             The Two Sides                    │
│                                              │
│  PropertyGet*  ← read values                │
│  PropertySet*  → write values               │
│                                              │
│  Each has a "Property Type" field that       │
│  determines the data source/target.          │
└─────────────────────────────────────────────┘
```

### Core Interfaces

| Interface | File | Purpose |
|---|---|---|
| `IProperty` | `Polymorphism/Properties/Fields/Base/IProperty.cs` | Base marker for all property fields |
| `TPropertyGet` | `Polymorphism/Properties/Fields/Base/TPropertyGet.cs` | Abstract base for getter properties |
| `TPropertySet` | `Polymorphism/Properties/Fields/Base/TPropertySet.cs` | Abstract base for setter properties |

### How a PropertyGet Works

```
PropertyGetDecimal.Get(Args args) → double
  └─ PropertyTypeGetDecimal.Get(args)
       ├─ if type = "Global Name Variable" → GlobalNameVariables.Get(name)
       ├─ if type = "Reflection Property" → ReflectionField.Get(target)
       ├─ if type = "Random Range" → Random.Range(min, max)
       ├─ if type = "Math Expression" → Parser.Evaluate(expression)
       ├─ if type = "Constant Value" → return stored value
       └─ ... (50+ other source types)
```

The `Get(Args args)` method is the universal entry point. It extracts a `GameObject` target from `args`, resolves it through the property type chain, and returns the value.

---

## Property Types by Data Type

### Getter Properties

| Class | Data Type | Base Type Class | File Prefix |
|---|---|---|---|
| `PropertyGetAnimation` | `AnimationClip` | `PropertyTypeGetAnimation` | `Get/AnimationClip/` |
| `PropertyGetAudio` | `AudioClip` | `PropertyTypeGetAudio` | `Get/Audio/` |
| `PropertyGetBool` | `bool` | `PropertyTypeGetBool` | `Get/Bool/` |
| `PropertyGetColor` | `Color` | `PropertyTypeGetColor` | `Get/Color/` |
| `PropertyGetDecimal` | `double` | `PropertyTypeGetDecimal` | `Get/Decimal/` |
| `PropertyGetDirection` | `Vector3` | `PropertyTypeGetDirection` | `Get/Direction/` |
| `PropertyGetGameObject` | `GameObject` | `PropertyTypeGetGameObject` | `Get/GameObject/` |
| `PropertyGetInstantiate` | `GameObject` | *(special)* | `Get/Instantiate/` |
| `PropertyGetInteger` | `int` | `PropertyTypeGetInteger` | `Get/Integer/` |
| `PropertyGetLocation` | `Location` | `PropertyTypeGetLocation` | `Get/Location/` |
| `PropertyGetMaterial` | `Material` | `PropertyTypeGetMaterial` | `Get/Material/` |
| `PropertyGetPosition` | `Vector3` | `PropertyTypeGetPosition` | `Get/Position/` |
| `PropertyGetRotation` | `Quaternion` | `PropertyTypeGetRotation` | `Get/Rotation/` |
| `PropertyGetScale` | `Vector3` | `PropertyTypeGetScale` | `Get/Scale/` |
| `PropertyGetScene` | `SceneReference` | `PropertyTypeGetScene` | `Get/Scene/` |
| `PropertyGetShield` | `IShield` | `PropertyTypeGetShield` | `Get/Shield/` |
| `PropertyGetSprite` | `Sprite` | `PropertyTypeGetSprite` | `Get/Sprite/` |
| `PropertyGetString` | `string` | `PropertyTypeGetString` | `Get/String/` |
| `PropertyGetTexture` | `Texture` | `PropertyTypeGetTexture` | `Get/Texture/` |
| `PropertyGetWeapon` | `IWeapon` | `PropertyTypeGetWeapon` | `Get/Weapon/` |

### Setter Properties

| Class | Data Type | Base Type Class |
|---|---|---|
| `PropertySetAnimation` | `AnimationClip` | `PropertyTypeSetAnimation` |
| `PropertySetAudio` | `AudioClip` | `PropertyTypeSetAudio` |
| `PropertySetBool` | `bool` | `PropertyTypeSetBool` |
| `PropertySetColor` | `Color` | `PropertyTypeSetColor` |
| `PropertySetGameObject` | `GameObject` | `PropertyTypeSetGameObject` |
| `PropertySetMaterial` | `Material` | `PropertyTypeSetMaterial` |
| `PropertySetNumber` | `double` | `PropertyTypeSetNumber` |
| `PropertySetShield` | `IShield` | `PropertyTypeSetShield` |
| `PropertySetSprite` | `Sprite` | `PropertyTypeSetSprite` |
| `PropertySetString` | `string` | `PropertyTypeSetString` |
| `PropertySetTexture` | `Texture` | `PropertyTypeSetTexture` |
| `PropertySetVector3` | `Vector3` | `PropertyTypeSetVector3` |
| `PropertySetWeapon` | `IWeapon` | `PropertyTypeSetWeapon` |

---

## Property Type Sources (Get)

Each data type has multiple "source" strategies. These are the `PropertyTypeGet*` subclasses. Here are the most common patterns:

### Decimal (68+ source types)

| Source Strategy | Description |
|---|---|
| `GetDecimalConstantValue` | Fixed number |
| `GetDecimalRandomRange` | Random float between min/max |
| `GetDecimalRandomUnit` | Random 0..1 |
| `GetDecimalReflectionField` | Read from any field/property via reflection |
| `GetDecimalReflectionProperty` | Read from any property via reflection |
| `GetDecimalMath` | Evaluate a math expression string |
| `GetDecimalGlobalName` | Read from a `GlobalNameVariables` asset |
| `GetDecimalGlobalList` | Read from a `GlobalListVariables` asset |
| `GetDecimalLocalName` | Read from a `LocalNameVariables` component |
| `GetDecimalLocalList` | Read from a `LocalListVariables` component |
| `GetDecimalLocalListLength` | Count of list elements |
| `GetDecimalGlobalListLength` | Count of global list elements |
| `GetDecimalLightIntensity` | Intensity of a Light component |
| `GetDecimalTransformChildCount` | Number of children |
| `GetDecimalTextLength` | Length of a string property |
| `GetDecimalScreenWidth/Height` | Screen dimensions |
| *Plus character-specific ones:* | Height, Radius, Speed, JumpForce, Defense, Poise, etc. |

### Bool (19+ source types)

| Source Strategy | Description |
|---|---|
| `GetBoolConstantValue` | Fixed true/false |
| `GetBoolRandom` | Random true/false |
| `GetBoolReflectionField` / `Property` | From any field/property |
| `GetBoolGlobalName/GlobalList/LocalName/LocalList` | From variables |
| `GetBoolGameObjectExists` | Whether a GameObject exists |
| `GetBoolGameObjectIsActive` | Whether a GameObject is active |
| `GetBoolGameObjectComponentEnabled` | Whether a component is enabled |
| `GetBoolLightActive` | Whether a Light is on |
| `GetBoolUIToggle` | Whether a UI Toggle is checked |
| *Character-specific:* | IsPlayer, IsDead, CanJump, etc. |

### String (19+ source types)

| Source Strategy | Description |
|---|---|
| `GetStringConstantValue` | Fixed text |
| `GetStringReflectionField` / `Property` | From any field/property |
| `GetStringGlobalName/GlobalList/LocalName/LocalList` | From variables |
| `GetStringGameObjectName` | Name of a GameObject |
| `GetStringTag` | Value of a Tag |
| `GetStringUIButton/Dropdown/InputField/Text` | From UI components |

### GameObject (22+ source types)

| Source Strategy | Description |
|---|---|
| `GetGameObjectConstant` | A specific GameObject reference |
| `GetGameObjectInstance` | The Args.self object |
| `GetGameObjectTarget` | The Args.target object |
| `GetGameObjectReflectionField` / `Property` | From any field/property |
| `GetGameObjectGlobalName/GlobalList/LocalName/LocalList` | From variables |
| `GetGameObjectTag` | Find by tag |
| `GetGameObjectByName` | Find by name |
| `GetGameObjectChild` | Find by child path |
| `GetGameObjectParent` | Get parent |
| `GetGameObjectComponent` | Get component's GameObject |
| `GetGameObjectLastInstantiated` | Last instantiated prefab |
| *Camera-specific:* | Camera, CameraMain, Shot, ShotMain, ShotPrevious |
| *Character-specific:* | Model, Bone, IKTarget, Instance, Interaction, Footstep, Prop, Player |

### Position (31+ source types)

| Source Strategy | Description |
|---|---|
| `GetPositionConstant` | Fixed Vector3 |
| `GetPositionReflectionField` / `Property` | From any field/property |
| `GetPositionGlobalName/GlobalList/LocalName/LocalList` | From variables |
| `GetPositionTarget` | Target position |
| `GetPositionSelf` | Self position |
| `GetPositionMarker` | From a Marker component |
| `GetPositionRandomSphere/Box` | Random position in volume |
| `GetPositionReflectionField/PropertyVector3` | From Vector3 field |
| `GetPositionCharacter/Bone/Bottom/Top` | Character-relative |
| `GetPositionCamera` | Camera position |

### Direction (38+ source types)

| Source Strategy | Description |
|---|---|
| `GetDirectionConstant` | Fixed direction |
| `GetDirectionReflectionField` / `Property` | From any field/property |
| `GetDirectionGlobalName/GlobalList/LocalName/LocalList` | From variables |
| `GetDirectionTargetToSelf` / `SelfToTarget` | Direction between objects |
| `GetDirectionTarget/Self` | Use target's/self's forward |
| `GetDirectionRandomSphere/Box/Circle` | Random direction |
| `GetDirectionCamera` | Camera forward |
| *Character-specific:* | Facing, Input, LocalInput, Moving |

---

## Property Type Sources (Set)

Setter sources determine *where* a value is written:

### Common Set Strategies

| Target | Description |
|---|---|
| `SetBoolConstant` | Ignored (set to value directly) |
| `SetBoolGlobalName/GlobalList/LocalName/LocalList` | Write to variable |
| `SetBoolReflectionField` / `Property` | Write via reflection |
| `SetBoolUIToggle` | Write to UI Toggle |
| `SetNumberGlobalName/GlobalList/LocalName/LocalList` | Write number to variable |
| `SetNumberReflectionField` / `Property` | Write via reflection |
| `SetNumberUIButton/Dropdown/InputField/Slider/Text` | Write to UI |
| `SetStringGlobalName/GlobalList/LocalName/LocalList` | Write string to variable |
| `SetStringReflectionField` / `Property` | Write via reflection |
| `SetStringUIButton/Dropdown/InputField/Text` | Write to UI |
| `SetVector3GlobalName/GlobalList/LocalName/LocalList` | Write Vector3 to variable |
| `SetVector3ReflectionField` / `Property` | Write via reflection |

---

## VisualScripting-Specific Properties

**File:** `VisualScripting/Properties/Get/Types/GameObjects/`

These are property getters that return VisualScripting component references for use in the VisualScripting system itself:

| Class | Returns |
|---|---|
| `GetGameObjectTrigger` | A `Trigger` component from a GameObject |
| `GetGameObjectHotspot` | A `Hotspot` component |
| `GetGameObjectConditions` | A `Conditions` component |
| `GetGameObjectActions` | An `Actions` component |

---

## How Args Work

**File:** `Common/Args/Args.cs`

`Args` is the universal context object threaded through the entire property system. It carries two GameObjects:

| Field | Purpose |
|---|---|
| `Args.Self` | The "owner" — usually the Trigger/Actions component's GameObject |
| `Args.Target` | The "subject" — usually the object that triggered the event (e.g., the colliding object) |

When an instruction or condition calls `PropertyGet*.Get(args)`, it uses `args.Self` and/or `args.Target` as the context for resolving the property source.

```csharp
// Example: a PropertyGetDecimal configured as "Reflection Field"
// resolves the field from args.Self (or args.Target) depending on setup.
```

---

## How to Use Properties in Code

### Reading Values (all types)

```csharp
[SerializeField] private PropertyGetDecimal    m_Speed     = new PropertyGetDecimal(5.0);
[SerializeField] private PropertyGetBool       m_IsInvincible = new PropertyGetBool(false);
[SerializeField] private PropertyGetString     m_CharacterName = new PropertyGetString("Hero");
[SerializeField] private PropertyGetGameObject m_Target    = new PropertyGetGameObject();
[SerializeField] private PropertyGetPosition   m_SpawnPos  = new PropertyGetPosition();
[SerializeField] private PropertyGetDirection  m_Forward   = new PropertyGetDirection();
[SerializeField] private PropertyGetColor      m_Tint      = new PropertyGetColor(Color.white);
[SerializeField] private PropertyGetInteger    m_Level     = new PropertyGetInteger(1);

void UseProperties(Args args)
{
    double   speed     = m_Speed.Get(args);
    bool     invincible = m_IsInvincible.Get(args);
    string   name      = m_CharacterName.Get(args);
    GameObject target  = m_Target.Get(args);
    Vector3  pos       = m_SpawnPos.Get(args);
    Vector3  dir       = m_Forward.Get(args);
    Color    tint      = m_Tint.Get(args);
    int      level     = m_Level.Get(args);
}
```

### Writing Values

```csharp
[SerializeField] private PropertySetNumber  m_SetHealth   = new PropertySetNumber();
[SerializeField] private PropertySetBool    m_SetActive   = new PropertySetBool();
[SerializeField] private PropertySetString  m_SetName     = new PropertySetString();
[SerializeField] private PropertySetVector3 m_SetPosition = new PropertySetVector3();

void WriteValues(Args args)
{
    m_SetHealth.Set(args, 100.0);       // writes to wherever Inspector says
    m_SetActive.Set(args, true);
    m_SetName.Set(args, "New Name");
    m_SetPosition.Set(args, Vector3.zero);
}
```

### Property Helper for Commonly-Used Data

When a property repeats across many instructions, create a factory method:

```csharp
// Shared helper: common "read health from Stats" pattern
public static PropertyGetDecimal CreateHealthProperty()
{
    return new PropertyGetDecimal(
        new GetDecimalReflectionField(
            typeof(Traits).GetField(
                nameof(Traits.RuntimeStats),
                BindingFlags.Public | BindingFlags.Instance
            )
        )
    );
}

// Usage in any Instruction:
private PropertyGetDecimal m_Health = CreateHealthProperty();
```

### Creating a Custom Getter Source

Extend `TPropertyTypeGet` for a decimal source:

```csharp
using GameCreator.Runtime.Common;
using UnityEngine;

[Title("Distance From Player")]
[Category("Custom/Distance")]
[Image(typeof(IconRuler), ColorTheme.Type.Blue)]

public class GetDecimalDistanceFromPlayer : PropertyTypeGetDecimal
{
    [SerializeField] private PropertyGetGameObject m_Player = new PropertyGetGameObject();

    public override double Get(Args args)
    {
        GameObject target = args.Target;
        GameObject player = this.m_Player.Get(args);
        if (target == null || player == null) return 0.0;

        return Vector3.Distance(target.transform.position, player.transform.position);
    }

    public override string String => $"distance {this.m_Player}";
}
```

### Creating a Custom Setter Target

```csharp
using GameCreator.Runtime.Common;
using UnityEngine;

[Title("My Stat")]
[Category("Custom/Stats")]
[Image(typeof(IconStat), ColorTheme.Type.Purple)]

public class SetNumberMyStat : PropertyTypeSetNumber
{
    [SerializeField] private PropertyGetGameObject m_Target = new PropertyGetGameObject();
    [SerializeField] private Stat m_Stat;

    public override void Set(Args args, double value)
    {
        GameObject target = this.m_Target.Get(args);
        if (target == null) return;

        Traits traits = target.Get<Traits>();
        traits?.RuntimeStats.Get(this.m_Stat.ID)?.SetValue((float)value);
    }

    public override string String => $"{this.m_Target} {this.m_Stat}";
}
```

### Composing Properties (Getter Chains)

Properties can reference other properties — e.g., a `PropertyGetPosition` set to "Get from Variable" reads the position from a `LocalNameVariables` component, which itself might be a `PropertyGetGameObject`:

```csharp
[Serializable]
public class ComposablePositionReader
{
    [SerializeField] private PropertyGetGameObject m_VariableHost = new PropertyGetGameObject();
    [SerializeField] private PropertyGetPosition   m_Position     = new PropertyGetPosition();

    public Vector3 Resolve(Args args)
    {
        // Override target with the variable host
        Args hostArgs = new Args(args.Self, m_VariableHost.Get(args));
        return m_Position.Get(hostArgs);
    }
}
```

### Using Properties With Unity Serialization In Custom Components

```csharp
public class MyDamageDealer : MonoBehaviour
{
    [SerializeField] private PropertyGetDecimal  m_Damage   = new PropertyGetDecimal(10f);
    [SerializeField] private PropertyGetGameObject m_Owner = new PropertyGetGameObject();

    public void ApplyDamage(GameObject victim)
    {
        Args args = new Args(this.gameObject, victim);
        float damage = (float)m_Damage.Get(args);

        HealthComponent health = victim.GetComponent<HealthComponent>();
        if (health != null) health.TakeDamage(damage, m_Owner.Get(args));
    }
}
```

The caller never needs to know *where* the value comes from or *where* it goes — that's configured in the Inspector.

---

## Polymorphism System

All `PropertyGet*` and `PropertySet*` classes extend the same polymorphism infrastructure:

| Base Class | File | Purpose |
|---|---|---|
| `TPolymorphicItem<T>` | `Common/Polymorphism/List/Implementations/TPolymorphicItem.cs` | Base for all polymorphic items (Conditions, Instructions, etc.) |
| `TPolymorphicList<T>` | `Common/Polymorphism/List/Implementations/TPolymorphicList.cs` | Serialized list base |
| `IPolymorphicItem` | `Common/Polymorphism/List/Interfaces/IPolymorphicItem.cs` | Item interface |
| `IPolymorphicList` | `Common/Polymorphism/List/Interfaces/IPolymorphicList.cs` | List interface |
| `TPropertyGet` | `Common/Polymorphism/Properties/Fields/Base/TPropertyGet.cs` | Base for all getter properties |
| `TPropertySet` | `Common/Polymorphism/Properties/Fields/Base/TPropertySet.cs` | Base for all setter properties |

This enables the Unity Inspector to show a dropdown of all available source types for a given property, thanks to `[SerializeReference]` and custom property drawers.
