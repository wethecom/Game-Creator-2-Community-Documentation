# GameCreator Inventory — Item System

**Namespace:** `GameCreator.Runtime.Inventory`  
**Source Root:** `Packages/Inventory/Runtime/Classes/Items/`

---

## 1. Item (ScriptableObject)

**File:** `ScriptableObjects/Item.cs`

```csharp
[CreateAssetMenu(fileName = "Item", menuName = "Game Creator/Inventory/Item")]
public class Item : ScriptableObject, ISerializationCallbackReceiver
```

The base definition for all inventory items. Each item is a Unity asset.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_ID` | `UniqueID` | Unique identifier |
| `m_Parent` | `Item` | Parent item (for inheritance) |
| `m_Prefab` | `GameObject` | World prefab for dropping/instantiating |
| `m_CanDrop` | `EnablerLayerMask` | Whether item can be dropped, with layer mask |
| `m_Info` | `Info` | Name, description, sprite, color, onCreate |
| `m_Shape` | `Shape` | Width, height, weight, max stack |
| `m_Price` | `Price` | Currency type, base value, buy/sell flags |
| `m_Properties` | `Properties` | Custom numeric/text properties |
| `m_Sockets` | `Sockets` | Attachable socket definitions |
| `m_Equip` | `Equip` | Equipment settings and instructions |
| `m_Usage` | `Usage` | Use settings, cooldown, consume behavior |
| `m_Crafting` | `Crafting` | Craft/dismantle/combine ingredients & instructions |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ID` | `IdString` | Unique ID |
| `Parent` | `Item` | Parent for inheritance hierarchy |
| `HasPrefab` | `bool` | Whether a world prefab is assigned |
| `CanDrop` | `bool` | Whether item can be dropped |
| `DropLayerMask` | `LayerMask` | Layer mask constraint for dropping |
| `Info` | `Info` | Name/description/sprite/color |
| `Shape` | `Shape` | Dimensions and weight |
| `Price` | `Price` | Currency and base value |
| `Properties` | `Properties` | Custom property definitions |
| `Sockets` | `Sockets` | Socket definitions |
| `Equip` | `Equip` | Equip settings |
| `Usage` | `Usage` | Usage settings |
| `Crafting` | `Crafting` | Crafting/dismantle settings |

### Static Fields

| Field | Type | Description |
|-------|------|-------------|
| `LastItemInstanceInstantiated` | `GameObject` | Last world instance created |
| `LastItemInstantiated` | `RuntimeItem` | Last runtime item instantiated |
| `LastItemDropped` | `RuntimeItem` | Last item dropped |
| `LastItemCreated` | `RuntimeItem` | Last item created via `CreateRuntimeItem()` |

### Events

| Event | Description |
|-------|-------------|
| `EventInstantiate` | Fired when an item prefab is instantiated in world |

### Methods

| Method | Description |
|--------|-------------|
| `InheritsFrom(IdString itemID)` | Walks parent chain checking if this item or any ancestor matches the given ID |
| `CreateRuntimeItem(Args args)` | Creates a new `RuntimeItem` from this definition, runs `OnCreate` instructions |
| `Drop(RuntimeItem, Vector3, Quaternion)` | Static: drops an item into the world (instantiates prefab) |
| `Instantiate(RuntimeItem, Vector3, Quaternion)` | Static: instantiates the prefab for a runtime item |

### Inheritance System

Items form a parent-child hierarchy via `m_Parent`. The `InheritsFrom()` method walks the chain, and many subsystems (Properties, Sockets, Equip, Usage) inherit behavior from parents when `InheritFromParent` or `ExecuteFromParent` is enabled.

---

## 2. Info

**File:** `Classes/Items/ScriptableObject/Info.cs`

```csharp
[Serializable]
public class Info
{
    [SerializeField] private PropertyGetString m_Name;
    [SerializeField] private PropertyGetString m_Description;
    [SerializeField] private PropertyGetSprite m_Sprite;
    [SerializeField] private PropertyGetColor m_Color;
    [SerializeField] private RunInstructionsList m_OnCreate;
    [SerializeField] private bool m_ExecuteFromParent;
}
```

| Method | Description |
|--------|-------------|
| `Name(Args)` | Resolves the item name |
| `Description(Args)` | Resolves the item description |
| `Sprite(Args)` | Resolves the item sprite |
| `Color(Args)` | Resolves the item color |
| `RunOnCreate(Item, Args)` | Runs `OnCreate` instructions (with parent chain support) |

---

## 3. Shape

**File:** `Classes/Items/ScriptableObject/Shape.cs`

```csharp
[Serializable]
public class Shape
{
    [SerializeField] private int m_Width = 1;
    [SerializeField] private int m_Height = 1;
    [SerializeField] private int m_Weight = 1;
    [SerializeField] private int m_MaxStack = 1;
}
```

| Property | Description |
|----------|-------------|
| `Width` | Cell width in grid (1 for list) |
| `Height` | Cell height in grid |
| `Weight` | Weight per item unit |
| `MaxStack` | Maximum stack size (auto-set to 1 if sockets exist) |

---

## 4. Price

**File:** `Classes/Items/ScriptableObject/Price.cs`

```csharp
[Serializable]
public class Price
{
    [SerializeField] private Currency m_Currency;
    [SerializeField] private int m_Value = 100;
    [SerializeField] private bool m_CanBuyFromMerchant = true;
    [SerializeField] private bool m_CanSellToMerchant = true;
}
```

| Property | Description |
|----------|-------------|
| `Currency` | The currency type required |
| `ValueRaw` | Base price value |
| `CanBuyFromMerchant` | Whether players can buy this from merchants |
| `CanSellToMerchant` | Whether players can sell this to merchants |

**Static method:** `GetValue(RuntimeItem)` — recursively sums base value + all socket attachment values.

---

## 5. RuntimeItem

**File:** `Classes/Items/Runtime/RuntimeItem.cs`

```csharp
[Serializable]
public class RuntimeItem
```

The runtime instance of an item. Created by `Item.CreateRuntimeItem()`.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ItemID` | `IdString` | The ID of the source Item |
| `RuntimeID` | `IdString` | Unique runtime instance ID |
| `Properties` | `RuntimeProperties` | Runtime property values (copy of Item properties) |
| `Sockets` | `RuntimeSockets` | Runtime socket state |
| `Bag` | `Bag` | The bag this item belongs to |
| `Item` | `Item` | The resolved source Item asset |
| `Weight` | `int` | Total weight including socket attachments |
| `Price` | `int` | Total price including socket attachments (recursive) |
| `Currency` | `Currency` | The currency from the source Item |
| `CanBuyFromMerchant` | `bool` | Delegates to `Item.Price.CanBuyFromMerchant` |
| `CanSellToMerchant` | `bool` | Delegates to `Item.Price.CanSellToMerchant` |
| `PropInstance` | `GameObject` | The instantiated world prop (set by equipment) |

### Static Fields (Tracking)

| Field | Description |
|-------|-------------|
| `Bag_LastItemAttemptedUse` | Last item that tried to be used |
| `Bag_LastItemAttemptedAdd` | Last item that tried to be added |
| `Bag_LastItemAttemptedRemove` | Last item that tried to be removed |
| `Bag_LastItemUsed` | Last successfully used item |
| `Bag_LastItemAdded` | Last successfully added item |
| `Bag_LastItemRemoved` | Last successfully removed item |
| `Bag_LastItemEquipped` | Last equipped item |
| `Bag_LastItemUnequipped` | Last unequipped item |
| `Socket_LastParentAttached` | Last parent in socket attach |
| `Socket_LastParentDetached` | Last parent in socket detach |
| `Socket_LastAttachmentAttached` | Last attachment in socket attach |
| `Socket_LastAttachmentDetached` | Last attachment in socket detach |
| `UI_LastItemHovered` | Last item hovered in UI |
| `UI_LastItemSelected` | Last item selected in UI |
| `UI_LastSocketHovered` | Last socket hovered in UI |
| `UI_LastSocketSelected` | Last socket selected in UI |
| `UI_LastPropertyHovered` | Last property hovered in UI |
| `UI_LastPropertySelected` | Last property selected in UI |

### Methods

| Method | Description |
|--------|-------------|
| `InheritsFrom(IdString)` | Checks if this runtime item's Item hierarchy matches the ID |
| `CanStack(RuntimeItem)` | Same item ID + equivalent properties + no sockets |
| `Equip()` | Runs equip conditions and on-equip instructions |
| `Unequip()` | Runs on-unequip instructions |
| `CanUse()` | Checks cooldown, arms busy, and usage conditions |
| `Use()` | Applies cooldown, runs on-use instructions |
| `Dismantle(float chance, Bag)` | Dismantles this item with a success chance |

### Constructors

| Constructor | Description |
|-------------|-------------|
| `RuntimeItem()` | Empty, for serialization |
| `RuntimeItem(Item)` | From item definition, copies properties and sockets |
| `RuntimeItem(RuntimeItem, bool withEmptySockets)` | Clone, optionally keeping socket attachments |

---

## 6. RuntimeProperties

**File:** `Classes/Items/Runtime/RuntimeProperties.cs`

```csharp
[Serializable]
public class RuntimeProperties : TSerializableDictionary<IdString, RuntimeProperty>
{
    public event Action EventChangeProperties;
}
```

Populated from `Properties.FlattenHierarchy()` at construction. Fires `EventChangeProperties` when any property changes. Has `OnAttach`/`OnDetach` methods to re-fire events when socket attachments change.

## 7. RuntimeProperty

**File:** `Classes/Items/Runtime/RuntimeProperty.cs`

```csharp
[Serializable]
public class RuntimeProperty
{
    public IdString ID { get; }
    public float Number { get; set; }
    public string Text { get; set; }
    public Sprite Icon { get; }
    public Color Color { get; }
}
```

| Method | Description |
|--------|-------------|
| `IsVisible(RuntimeItem)` | Checks visibility setting on source Property |
| `GetTotalNumber(RuntimeItem)` | Sums this property's value + attachments' values |
| `Equivalent(RuntimeProperty)` | Same ID and Number (within float tolerance) |
| `Equivalent(Property)` | Same ID and Number |

---

## 8. RuntimeSockets & RuntimeSocket

### RuntimeSockets

**File:** `Classes/Items/Runtime/RuntimeSockets.cs`

```csharp
[Serializable]
public class RuntimeSockets : TSerializableDictionary<IdString, RuntimeSocket>
{
    public static event Action<RuntimeItem, RuntimeItem> EventAttachRuntimeItem;
    public static event Action<RuntimeItem, RuntimeItem> EventDetachRuntimeItem;
    public event Action EventChangeSocket;
}
```

| Method | Description |
|--------|-------------|
| `Attach(RuntimeItem, RuntimeItem)` | Finds best socket and attaches |
| `Detach(RuntimeItem, RuntimeItem)` | Finds and detaches by attachment |
| `AttachToSocket(RuntimeItem, IdString, RuntimeItem)` | Direct socket attach |
| `DetachFromSocket(RuntimeItem, IdString)` | Direct socket detach |
| `CopyFrom(RuntimeItem)` | Copy socket state from another runtime item |

### RuntimeSocket

**File:** `Classes/Items/Runtime/RuntimeSocket.cs`

```csharp
[Serializable]
public class RuntimeSocket
{
    public bool HasAttachment { get; }
    public RuntimeItem Attachment { get; }
    public IdString SocketID { get; }
}
```

| Method | Description |
|--------|-------------|
| `CanAttach(RuntimeItem)` | Checks if attachment inherits from socket's base item |
| `Attach(RuntimeItem)` | Attaches (auto-detaches previous) |
| `Detach()` | Detaches and returns the attachment |

---

## 9. Properties (ScriptableObject Definitions)

### Property

**File:** `Classes/Items/ScriptableObject/Properties/Property.cs`

```csharp
[Serializable]
public class Property : TPolymorphicItem<Property>, IItemListEntry
{
    public enum Visibility { AlwaysVisible, HideIfZero, Hidden }
    [Flags]
    public enum HideElement { Number = 1, Text = 2, Icon = 4 }
    
    public IdString ID { get; }
    public Visibility Visible { get; }
    public HideElement Hide { get; }
    public Sprite Icon { get; }
    public Color Tint { get; }
    public float Number { get; set; }
    public string Text(Args args) { }
}
```

### Properties

**File:** `Classes/Items/ScriptableObject/Properties/Properties.cs`

```csharp
[Serializable]
public class Properties : TItemList<Property>
{
    [SerializeField] private PropertiesOverrides m_Overrides;
}
```

| Method | Description |
|--------|-------------|
| `Get(IdString, Item)` | Finds property in this item or parent hierarchy |
| `IsInherited(IdString)` | True if property comes from parent (not overridden) |
| `FlattenHierarchy(Item)` | Static: builds merged dictionary from item + parents with overrides |

### PropertyOverride & PropertiesOverrides

**File:** `Classes/Items/ScriptableObject/Properties/PropertyOverride.cs`

```csharp
[Serializable]
public class PropertyOverride
{
    public bool Override { get; }
    public float Number { get; }
}
```

**PropertiesOverrides:** `TSerializableDictionary<IdString, PropertyOverride>` — used to override parent property values in child items.

---

## 10. Sockets (ScriptableObject Definitions)

### Socket

**File:** `Classes/Items/ScriptableObject/Sockets/Socket.cs`

```csharp
[Serializable]
public class Socket : TPolymorphicItem<Socket>, IItemListEntry
{
    [SerializeField] private Item m_Base;
    [SerializeField] private IdString m_SocketID;
    
    public Socket Clone { get; }
    public Item Base { get; }
    public IdString ID { get; }
}
```

### Sockets

**File:** `Classes/Items/ScriptableObject/Sockets/Sockets.cs`

```csharp
[Serializable]
public class Sockets : TItemList<Socket>
{
    [SerializeField] private GameObject m_PrefabSocket;
    public GameObject PrefabSocket { get; }
    public static Dictionary<IdString, Socket> FlattenHierarchy(Item item);
}
```

`FlattenHierarchy` builds a merged socket map from item and parent items (when `InheritFromParent` is enabled).

---

## 11. Shared Types

### IItemListEntry

**File:** `Classes/Items/ScriptableObject/Shared/IItemListEntry.cs`

```csharp
public interface IItemListEntry
{
    public IdString ID { get; }
}
```

### TItemList\<T\>

**File:** `Classes/Items/ScriptableObject/Shared/TItemList.cs`

```csharp
[Serializable]
public abstract class TItemList<T> where T : IItemListEntry
{
    [SerializeField] private bool m_InheritFromParent = true;
    [SerializeField] protected T[] m_List;
    
    public int ListLength { get; }
    public bool InheritFromParent { get; }
    public T Get(int index);
}
```

Base class for `Properties`, `Sockets`, and other list-based item sub-systems.

---

## 12. Crafting

**File:** `Classes/Items/ScriptableObject/Craft/Crafting.cs`

```csharp
[Serializable]
public class Crafting
{
    [SerializeField] private Ingredient[] m_Ingredients;
    [SerializeField] private bool m_CanCraft;
    [SerializeField] private bool m_CanCombine;
    [SerializeField] private RunConditionsList m_ConditionsCraft;
    [SerializeField] private RunInstructionsList m_InstructionsOnCraft;
    [SerializeField] private bool m_CanDismantle;
    [SerializeField] private RunConditionsList m_ConditionsDismantle;
    [SerializeField] private RunInstructionsList m_InstructionsOnDismantle;
}
```

### Static Fields

| Field | Description |
|-------|-------------|
| `LastItemAttemptedCraft` | Last item checked for craft |
| `LastItemAttemptedDismantle` | Last item checked for dismantle |
| `LastItemCrafted` | Last successfully crafted RuntimeItem |
| `LastItemDismantled` | Last successfully dismantled RuntimeItem |

### Static Events

| Event | Description |
|-------|-------------|
| `EventCraft` | Fired on successful craft |
| `EventDismantle` | Fired on successful dismantle |

### Methods

| Method | Description |
|--------|-------------|
| `CanCraft(Item, Bag input, Bag output)` | Checks conditions, output space, and enough ingredients |
| `EnoughCraftingIngredients(Item, Bag)` | Checks input bag has all required ingredients |
| `Craft(Item, Bag input, Bag output)` | Removes ingredients from input, adds result to output, runs instructions |
| `CanDismantle(Item, Bag input, Bag output)` | Checks conditions and item exists in input |
| `Dismantle(Item, Bag input, Bag output, float chance)` | Dismantles by item type |
| `Dismantle(RuntimeItem, Bag input, Bag output, float chance)` | Dismantles by specific runtime item |

The `ProcessDismantle` private method iterates ingredients with per-item random chance, adding results to output bag.

### Ingredient

**File:** `Classes/Items/ScriptableObject/Craft/Ingredient.cs`

```csharp
[Serializable]
public class Ingredient : TPolymorphicItem<Ingredient>
{
    [SerializeField] private Item m_Item;
    [SerializeField] private int m_Amount = 1;
    
    public Item Item { get; }
    public int Amount { get; }
}
```

---

## 13. Equip

**File:** `Classes/Items/ScriptableObject/Equip/Equip.cs`

```csharp
[Serializable]
public class Equip
{
    [SerializeField] private bool m_IsEquippable;
    [SerializeField] private GameObject m_Prefab;
    [SerializeField] private RunConditionsList m_ConditionsEquip;
    [SerializeField] private RunInstructionsList m_InstructionsOnEquip;
    [SerializeField] private RunInstructionsList m_InstructionsOnUnequip;
    [SerializeField] private bool m_ExecuteFromParent;
}
```

| Static Method | Description |
|---------------|-------------|
| `RunCanEquip(Item, Args)` | Checks equip conditions (with parent chain) |
| `RunOnEquip(Item, Args)` | Runs on-equip instructions |
| `RunOnUnequip(Item, Args)` | Runs on-unequip instructions |

## 14. Usage

**File:** `Classes/Items/ScriptableObject/Usage/Usage.cs`

```csharp
[Serializable]
public class Usage
{
    [SerializeField] private bool m_CanUse = false;
    [SerializeField] private bool m_ConsumeWhenUse = true;
    [SerializeField] private PropertyGetDecimal m_Cooldown;
    [SerializeField] private RunConditionsList m_ConditionsCanUse;
    [SerializeField] private RunInstructionsList m_InstructionsOnUse;
    [SerializeField] private bool m_ExecuteFromParent = false;
}
```

| Property / Method | Description |
|-------------------|-------------|
| `AllowUse` | Whether item can be used |
| `ConsumeWhenUse` | Whether to remove one from stack on use |
| `GetCooldownDuration(Args)` | Resolves cooldown duration |
| `RunCanUse(Item, Args)` | Static: checks usage conditions (with parent chain) |
| `RunOnUse(Item, Args)` | Static: runs on-use instructions |

## 15. Equip / Usage Runner Pipeline

```
RuntimeItem.CanUse()
  ├─ Check Bag.Wearer character arms busy
  ├─ Check Bag.Cooldowns.GetCooldown(Item).IsReady
  └─ Usage.RunCanUse(Item, args)
       └─ Checks m_ConditionsCanUse conditions

RuntimeItem.Use()
  ├─ CanUse()
  ├─ Set Arms Busy
  ├─ Bag.Cooldowns.SetCooldown(Item, args)
  ├─ Usage.RunOnUse(Item, args)
  ├─ Remove Arms Busy
  └─ If ConsumeWhenUse → Bag.Content.Remove(this)

RuntimeItem.Equip()
  ├─ Equip.RunCanEquip(Item, args) → conditions
  └─ Equip.RunOnEquip(Item, args) → instructions

RuntimeItem.Unequip()
  └─ Equip.RunOnUnequip(Item, args) → instructions
```
