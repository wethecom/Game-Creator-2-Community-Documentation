# Property Types — Parameter Get/Set

**Namespace:** `GameCreator.Runtime.Behavior`  
**Directory:** `Properties/Get/` and `Properties/Set/`

---

## 1. Overview

Property types bridge the Behavior package's `RuntimeData` parameter system into GameCreator's property system. Each type implements `PropertyTypeGet{T}` or `PropertyTypeSet{T}` and reads/writes a named parameter on a `Processor` component via `processor.RuntimeData.GetParameter(name)` / `SetParameter(name, value)`.

**Common pattern (all types):**

| Field | Type | Default | Description |
|---|---|---|---|
| `m_Processor` | `PropertyGetGameObject` | `GetGameObjectSelf` | Reference to the `Processor` |
| `m_Name` | `IdString` | — | Parameter name to read/write |

---

## 2. Getter Property Types — `Properties/Get/`

Retrieve a parameter value from a Processor's runtime data.

| Getter | Base Class | File | Returns |
|---|---|---|---|
| `GetBoolParameter` | `PropertyTypeGetBool` | `Properties/Get/Bool/GetBoolParameter.cs` | `Convert.ToBoolean(value)` |
| `GetColorParameter` | `PropertyTypeGetColor` | `Properties/Get/Color/GetColorParameter.cs` | `(Color) value` |
| `GetDecimalParameter` | `PropertyTypeGetDecimal` | `Properties/Get/Decimal/GetDecimalParameter.cs` | `(double) value` |
| `GetDirectionParameter` | `PropertyTypeGetDirection` | `Properties/Get/Direction/GetDirectionParameter.cs` | Direction from position/normal |
| `GetGameObjectParameter` | `PropertyTypeGetGameObject` | `Properties/Get/GameObject/GetGameObjectParameter.cs` | `(GameObject) value` |
| `GetLocationParameter` | `PropertyTypeGetLocation` | `Properties/Get/Location/GetLocationParameter.cs` | Location compound value |
| `GetPositionParameter` | `PropertyTypeGetPosition` | `Properties/Get/Position/GetPositionParameter.cs` | `(Vector3) value` |
| `GetRotationParameter` | `PropertyTypeGetRotation` | `Properties/Get/Rotation/GetRotationParameter.cs` | `(Quaternion) value` |
| `GetSpriteParameter` | `PropertyTypeGetSprite` | `Properties/Get/Sprite/GetSpriteParameter.cs` | `(Sprite) value` |
| `GetStringParameter` | `PropertyTypeGetString` | `Properties/Get/String/GetStringParameter.cs` | `value?.ToString()` |
| `GetTextureParameter` | `PropertyTypeGetTexture` | `Properties/Get/Texture/GetTextureParameter.cs` | `(Texture) value` |

**Common Unity metadata:**

| Attribute | Value |
|---|---|
| `Title` | Parameter |
| `Category` | `Behavior/Parameter` |
| `Image` | `IconProcessor` (Blue) |
| `Keywords` | Processor, Behavior Tree, State Machine, Finite, FSM, GOAP, Goal, Blackboard, Value |

---

## 3. Setter Property Types — `Properties/Set/`

Write a value to a Processor's runtime parameter.

| Setter | Base Class | File | Sets |
|---|---|---|---|
| `SetBoolParameter` | `PropertyTypeSetBool` | `Properties/Set/Bool/SetBoolParameter.cs` | `SetParameter(name, value)` + `Get` reader |
| `SetColorParameter` | `PropertyTypeSetColor` | `Properties/Set/Color/SetColorParameter.cs` | `SetParameter(name, value)` |
| `SetGameObjectParameter` | `PropertyTypeSetGameObject` | `Properties/Set/GameObject/SetGameObjectParameter.cs` | `SetParameter(name, value)` |
| `SetNumberParameter` | `PropertyTypeSetNumber` | `Properties/Set/Number/SetNumberParameter.cs` | `SetParameter(name, (double)value)` |
| `SetSpriteParameter` | `PropertyTypeSetSprite` | `Properties/Set/Sprite/SetSpriteParameter.cs` | `SetParameter(name, value)` |
| `SetStringParameter` | `PropertyTypeSetString` | `Properties/Set/String/SetStringParameter.cs` | `SetParameter(name, value)` |
| `SetTextureParameter` | `PropertyTypeSetTexture` | `Properties/Set/Texture/SetTextureParameter.cs` | `SetParameter(name, value)` |
| `SetVector3Parameter` | `PropertyTypeSetVector3` | `Properties/Set/Vector3/SetVector3Parameter.cs` | `SetParameter(name, value)` |

**Common Unity metadata:**

| Attribute | Value |
|---|---|
| `Title` | Parameter |
| `Category` | `Behavior/Parameter` |
| `Image` | `IconProcessor` (Blue) |
| `Keywords` | Processor, Behavior, Finite, State, Machine, FSM, Goal, GOAP, Blackboard, Value |

---

## 4. Parameter Resolution

All getter/setter types follow the same resolution pattern:

```
Processor processor = m_Processor.Get<Processor>(args);
if (processor == null) return default;
object value = processor.RuntimeData.GetParameter(m_Name.String);
```

The parameter must be defined in the graph's `Parameters` list (or an override) and match by name. Types are cast from `object` to the expected target type.

---

## 5. Implementation Example

### `GetBoolParameter` — `Properties/Get/Bool/GetBoolParameter.cs`

```csharp
[Title("Parameter")]
[Category("Behavior/Parameter")]
[Image(typeof(IconProcessor), ColorTheme.Type.Blue)]
[Description("Returns the boolean value from a Processor's Parameter")]
[Serializable, HideLabelsInEditor]
public class GetBoolParameter : PropertyTypeGetBool
{
    [SerializeField] private PropertyGetGameObject m_Processor = GetGameObjectSelf.Create();
    [SerializeField] private IdString m_Name;

    public override bool Get(Args args)
    {
        Processor processor = this.m_Processor.Get<Processor>(args);
        if (processor == null) return default;
        object value = processor.RuntimeData.GetParameter(this.m_Name.String);
        return value != null ? Convert.ToBoolean(value) : default;
    }

    public override string String => $"{this.m_Processor}[{m_Name}]";
}
```

### `SetBoolParameter` — `Properties/Set/Bool/SetBoolParameter.cs`

```csharp
[Title("Parameter")]
[Category("Behavior/Parameter")]
[Image(typeof(IconProcessor), ColorTheme.Type.Blue)]
[Description("Sets the boolean value of a Processor's Parameter")]
[Serializable, HideLabelsInEditor]
public class SetBoolParameter : PropertyTypeSetBool
{
    [SerializeField] private PropertyGetGameObject m_Processor = GetGameObjectSelf.Create();
    [SerializeField] private IdString m_Name;

    public override void Set(bool value, Args args)
    {
        Processor processor = this.m_Processor.Get<Processor>(args);
        if (processor == null) return;
        processor.RuntimeData.SetParameter(this.m_Name.String, value);
    }

    public override bool Get(Args args) { /* reads the parameter back */ }
    public override string String => $"{this.m_Processor}[{m_Name}]";
}
```

---

## 6. Complete File Listing

```
Properties/
├── Get/
│   ├── Bool/GetBoolParameter.cs
│   ├── Color/GetColorParameter.cs
│   ├── Decimal/GetDecimalParameter.cs
│   ├── Direction/GetDirectionParameter.cs
│   ├── GameObject/GetGameObjectParameter.cs
│   ├── Location/GetLocationParameter.cs
│   ├── Position/GetPositionParameter.cs
│   ├── Rotation/GetRotationParameter.cs
│   ├── Sprite/GetSpriteParameter.cs
│   ├── String/GetStringParameter.cs
│   └── Texture/GetTextureParameter.cs
└── Set/
    ├── Bool/SetBoolParameter.cs
    ├── Color/SetColorParameter.cs
    ├── GameObject/SetGameObjectParameter.cs
    ├── Number/SetNumberParameter.cs
    ├── Sprite/SetSpriteParameter.cs
    ├── String/SetStringParameter.cs
    ├── Texture/SetTextureParameter.cs
    └── Vector3/SetVector3Parameter.cs
```
