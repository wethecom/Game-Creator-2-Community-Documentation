# GameCreator Inventory — Equipment & Currency

**Namespace:** `GameCreator.Runtime.Inventory`

---

## 1. Equipment System

### Equipment (ScriptableObject)

**File:** `ScriptableObjects/Equipment.cs`

```csharp
[CreateAssetMenu(fileName = "Equipment", menuName = "Game Creator/Inventory/Equipment")]
public class Equipment : ScriptableObject
{
    [SerializeField] private EquipmentSlots m_Slots = new EquipmentSlots();
    public EquipmentSlot[] Slots => m_Slots.Slots;
}
```

Defines a set of equipment slots (e.g., "Weapon", "Shield", "Helmet"). Each slot constrains which items can be equipped there.

### EquipmentSlots

**File:** `Classes/Equipment/EquipmentSlots.cs`

```csharp
[Serializable]
public class EquipmentSlots
{
    [SerializeField] private EquipmentSlot[] m_Slots = Array.Empty<EquipmentSlot>();
    public EquipmentSlot[] Slots => m_Slots;
}
```

### EquipmentSlot

**File:** `Classes/Equipment/EquipmentSlot.cs`

```csharp
[Serializable]
public class EquipmentSlot : TPolymorphicItem<EquipmentSlot>
{
    [SerializeField] private Item m_Base;        // The base item type this slot accepts
    [SerializeField] private HandleField m_Handle = new HandleField();
    
    public Item Base => this.m_Base;
    public HandleResult Get(Args args) => this.m_Handle.Get(args);
}
```

Each slot:
- Has a `Base` item — only items that `InheritsFrom(Base.ID)` can be equipped here
- Has a `HandleField` — defines the bone, position, and rotation for the equipped item's visual prefab

### EquipmentIndex

**File:** `Classes/Equipment/EquipmentIndex.cs`

```csharp
[Serializable]
public class EquipmentIndex
{
    [SerializeField] private Equipment m_Equipment;
    [SerializeField] private int m_Index;
    
    public int Index => this.m_Index;
}
```

A serializable reference to a specific equipment slot (used in VS properties).

### Equipment Flow Overview

```
Item.IsEquippable = true
  └─ Item.Equip.Prefab = visual prefab
  └─ Item.Equip.ConditionsEquip → RunConditionsList
  └─ Item.Equip.InstructionsOnEquip → RunInstructionsList
  └─ Item.Equip.InstructionsOnUnequip → RunInstructionsList

Bag.Equipment.CanEquip(runtimeItem)
  ├─ IsEquippable? Has slot that accepts item's base?
  └─ Already equipped?

Bag.Equipment.Equip(runtimeItem, slot)
  ├─ CanEquip check
  ├─ If slot occupied → Unequip existing
  ├─ If item already equipped elsewhere → Unequip first
  ├─ runtimeItem.Equip() → runs conditions & on-equip instructions
  ├─ EquipmentRuntimeSlot.Equip() → attach prefab to character bone
  └─ Fire EventEquip

Bag.Equipment.Unequip(runtimeItem)
  ├─ runtimeItem.Unequip() → runs on-unequip instructions
  ├─ EquipmentRuntimeSlot.Unequip() → remove prefab
  └─ Fire EventUnequip
```

### EquipmentRuntimeSlot

**File:** `Classes/Bag/Equipment/EquipmentRuntimeSlot.cs`

Manages the runtime state of one slot:

| Method | Description |
|--------|-------------|
| `Equip(Bag, HandleResult, RuntimeItem)` | Attaches equip prefab to character bone or world transform, sets up Prop component for sockets |
| `Unequip(Bag)` | Removes equip prefab from character |

Handles both `Character.Props.AttachPrefab` (for character-equipped items) and direct transform parenting (for non-character wearers).

### EquipmentRuntime

**File:** `Classes/Bag/Equipment/EquipmentRuntime.cs`

```csharp
[Serializable]
public class EquipmentRuntime : TSerializableDictionary<int, EquipmentRuntimeSlot>
{
    internal void SyncWithEquipment(Equipment equipment);
}
```

Synchronizes the dictionary keys with the Equipment slot definitions (creating new `EquipmentRuntimeSlot` entries as needed).

### Socket Attach/Detach via Equipment

**File:** `Classes/Bag/Equipment/BagEquipment.cs` (lines 353–437)

The equipment layer handles socket operations:

- **AttachTo(runtimeItem, attachment)**: Unequips both items if currently equipped, performs socket attach, then re-equips the parent if needed
- **DetachFrom(runtimeItem, socketID)**: Unequips the parent, performs socket detach, then re-equips

This ensures visual props are properly updated when modifying socketed items.

---

## 2. Currency System

### Currency (ScriptableObject)

**File:** `ScriptableObjects/Currency.cs`

```csharp
[CreateAssetMenu(fileName = "Currency", menuName = "Game Creator/Inventory/Currency")]
public class Currency : ScriptableObject
{
    [SerializeField] private Coins m_Coins = new Coins();
    [SerializeField] private UniqueID m_UniqueID = new UniqueID();
    
    public Coins Coins => this.m_Coins;
    public IdString ID => this.m_UniqueID.Get;
}
```

A currency type with multiple coin denominations (e.g., Gold: Platinum=100, Gold=1, Silver=1/100).

### Coins

**File:** `Classes/Currency/Coins.cs`

```csharp
[Serializable]
public class Coins : TPolymorphicList<Coin>
{
    [SerializeReference] private Coin[] m_List = { new Coin("Guiles", 1) };
    
    public Coin this[int index] => this.m_List[index];
    public override int Length => this.m_List.Length;
    public int[] Values(int amount) { ... }
}
```

`Values(amount)` converts a total amount into per-coin-denomination values, sorted by multiplier descending.

Example: `total=123`, coins=[Gold(100), Silver(10), Copper(1)] → `[1, 2, 3]`

### Coin

**File:** `Classes/Currency/Coin.cs`

```csharp
[Serializable]
public class Coin : TPolymorphicItem<Coin>
{
    public int Multiplier => this.m_Value;  // Exchange rate relative to base
    public string Name => ...;
    public Sprite Icon => ...;
    public Color Tint => ...;
}
```

### CoinSelect

**File:** `Classes/Currency/CoinSelect.cs`

```csharp
[Serializable]
public class CoinSelect
{
    [SerializeField] private Currency m_Currency;
    [SerializeField] private int m_CoinIndex = 0;
    
    public Currency Currency { get; }
    public Coin Coin { get; }
    public int GetCoinAmount(int amount);
}
```

References a specific coin within a currency. Used in UI (e.g., showing individual coin icons/amounts).

### Wealth Management

See `IBagWealth` and `BagWealth` in Inventory.md (§9). Bags store currency amounts as `IdString → int` dictionaries.

Key operations: `Get`, `Set`, `Add`, `Subtract` — all available by both `Currency` reference and `IdString`.

---

## 3. Prop Component

**File:** `Components/Prop.cs`

```csharp
[AddComponentMenu("Game Creator/Inventory/Prop")]
public class Prop : MonoBehaviour, ISerializationCallbackReceiver
```

Attached to world item instances. Manages visual socket attachments:

| Method | Description |
|--------|-------------|
| `Setup(RuntimeItem)` | Initializes from a runtime item, syncs sockets |
| `RefreshSockets()` | Instantiates/destroys socket prefab children based on socket state |
| `Create(GameObject, RuntimeItem)` | Static factory to add and setup Prop |

On serialization, syncs socket dictionary with the item's socket definitions.

### PropSockets

```csharp
[Serializable]
public class PropSockets : TSerializableDictionary<IdString, Transform>
```

Maps socket IDs to child transforms on the prop prefab, defining where socket attachments appear visually.
