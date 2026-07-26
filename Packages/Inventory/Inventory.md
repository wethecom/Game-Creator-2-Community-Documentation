# GameCreator Inventory — Overview & Architecture

**Namespace:** `GameCreator.Runtime.Inventory`  
**Assembly:** `GameCreator.Runtime.Inventory`  
**Source Root:** `Packages/Inventory/Runtime/`  
**Documentation:** Covers architecture, core components, managers, settings, and the bag system.

---

## 1. Package Structure

```
Runtime/
├── Components/            # MonoBehaviour components (Bag, Merchant, Prop)
├── ScriptableObjects/     # Asset definitions (Item, Equipment, Currency, LootTable, skins)
├── Classes/
│   ├── Bag/               # Bag type implementations, shape, content, equipment, cooldowns, wealth
│   ├── Items/             # Runtime items, properties, sockets, crafting, equipping, usage
│   ├── Currency/          # Coin denominations and selection
│   ├── Equipment/         # Equipment slot definitions
│   ├── Helpers/           # AnyOrBag, AnyOrItem helper types
│   ├── Loot/              # Loot entries, lists, last-loot tracking
│   ├── Memories/          # Save/load serialization (MemoryBag, tokens)
│   ├── Merchant/          # Merchant info (name/description)
│   ├── Properties/        # Property getter/setter polymorphism fields for VS
│   └── Stock/             # Initial stock and wealth definitions
├── Settings/              # InventoryRepository, Catalogue, InventorySettings
├── UI/UnityUI/            # All UI components (bag, merchant, tinker, equipment, tooltips, etc.)
├── Variables/             # ValueItem, ValueLootTable, ValueRuntimeItem (for VS variables)
├── VisualScripting/       # Conditions, Events, Instructions for VS integration
└── Icons/                 # Editor icon assets for all inventory types
```

---

## 2. Architecture Diagram

```
                    ┌──────────────────────────┐
                    │    InventoryRepository    │  (Settings asset - singleton)
                    │      (contains Catalogue) │
                    └──────────┬───────────────┘
                               │ Items.Get(id)
                               ▼
     ┌──────────────────────────────────────────────┐
     │                   Item                        │  (ScriptableObject)
     │  ┌──────┬──────┬──────┬──────┬──────┬──────┐  │
     │  │ Info │Shape │Price │Equip │Usage │Craft │  │
     │  │      │      │      │      │      │      │  │
     │  │Props │Socks │      │      │      │      │  │
     │  └──────┴──────┴──────┴──────┴──────┴──────┘  │
     └────────────────────┬─────────────────────────┘
                          │ CreateRuntimeItem()
                          ▼
     ┌──────────────────────────────────────────────┐
     │               RuntimeItem                     │  (Serializable class)
     │  ┌──────────────┬──────────────────────┐     │
     │  │ RuntimeProps │   RuntimeSockets      │     │
     │  │ (Dictionary) │   (Dictionary)        │     │
     │  └──────────────┴──────────────────────┘     │
     │  ItemID, RuntimeID, Bag, Weight, Price       │
     └────────────────────┬─────────────────────────┘
                          │ Belongs to
                          ▼
     ┌──────────────────────────────────────────────┐
     │              Bag (MonoBehaviour)              │
     │                                              │
     │  ┌──────────┐ ┌────────┐ ┌───────────────┐  │
     │  │ TBag     │ │ Stock  │ │ BagSkin (UI)  │  │
     │  │ (ref)    │ │ (ref)  │ │               │  │
     │  └────┬─────┘ └────────┘ └───────────────┘  │
     │       │                                      │
     │  ┌────┴──────────────────────────────┐       │
     │  │           IBag Shape              │       │
     │  │  BagShapeList / BagShapeGrid      │       │
     │  └────┬──────────────────────────────┘       │
     │       │                                      │
     │  ┌────┴──────────────────────────────┐       │
     │  │           IBag Content            │       │
     │  │  BagContentList / BagContentGrid  │       │
     │  │  Cell[] with stackable linked     │       │
     │  │  list of RuntimeItems             │       │
     │  └────┬──────────────────────────────┘       │
     │       │                                      │
     │  ┌────┴──────────────────────────────┐       │
     │  │         IBag Equipment            │       │
     │  │  BagEquipment + EquipmentRuntime  │       │
     │  │  slot → EquipmentRuntimeSlot      │       │
     │  └────┬──────────────────────────────┘       │
     │       │                                      │
     │  ┌────┴──────────────────────────────┐       │
     │  │         IBag Cooldowns            │       │
     │  │  BagCooldowns → Cooldowns dict    │       │
     │  └────┬──────────────────────────────┘       │
     │       │                                      │
     │  ┌────┴──────────────────────────────┐       │
     │  │          IBag Wealth              │       │
     │  │  BagWealth → BagWealthMap dict    │       │
     │  └───────────────────────────────────┘       │
     └──────────────────────────────────────────────┘
```

---

## 3. Bag Component

**File:** `Components/Bag.cs`  
**AddComponentMenu:** `Game Creator/Inventory/Bag`

The central inventory container. Every entity with an inventory needs a `Bag` component.

```csharp
[AddComponentMenu("Game Creator/Inventory/Bag")]
[DisallowMultipleComponent]
public class Bag : MonoBehaviour
```

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Bag` | `TBag` (SerializeReference) | The bag type strategy — `BagList` or `BagGrid` |
| `m_Stock` | `Stock` | Initial item and wealth definitions |
| `m_SkinUI` | `BagSkin` | UI prefab skin to display this bag |
| `m_Wearer` | `PropertyGetGameObject` | The character/entity that wears this bag |

### Runtime Properties

| Property | Type | Description |
|----------|------|-------------|
| `Args` | `Args` | Args for this bag (self, wearer) |
| `Type` | `Type` | Runtime type of the bag strategy |
| `Shape` | `IBagShape` | Shape interface (grid dimensions, weight limits) |
| `Content` | `IBagContent` | Content interface (items, add/remove/move) |
| `Equipment` | `IBagEquipment` | Equipment interface (equip/unequip) |
| `Cooldowns` | `IBagCooldowns` | Cooldown interface (item use cooldowns) |
| `Wealth` | `IBagWealth` | Wealth interface (currency management) |
| `Wearer` | `GameObject` | The resolved wearer |

### Events

| Event | Signature | Description |
|-------|-----------|-------------|
| `EventChange` | `Action` | Fired when shape, content, equipment, or wealth changes |
| `EventOpenUI` | `Action` | Fired when the bag UI is opened |

### Public Methods

| Method | Description |
|--------|-------------|
| `OpenUI()` | Opens the bag UI if no other inventory UI is already open |

### Initialization (Awake)

1. Sets up `Args(self, wearer)`
2. Wires sub-system events → `EventChange`
3. Calls `m_Bag.OnAwake(this)`
4. Processes `m_Stock` — adds initial items and wealth

### UI Opening Flow

`OpenUI()` → checks `MerchantUI.IsOpen`, `TinkerUI.IsOpen`, `TBagUI.IsOpen` → instantiates skin → finds `TBagUI` component → calls `OpenUI(bag)`.

---

## 4. Bag Type Strategy (TBag)

**File:** `Classes/Bag/Bags/TBag.cs`

```csharp
public abstract class TBag : IBag
```

### Interface: IBag

**File:** `Classes/Bag/Bags/IBag.cs`

```csharp
public interface IBag
{
    IBagShape Shape { get; }
    IBagContent Content { get; }
    IBagEquipment Equipment { get; }
    IBagCooldowns Cooldowns { get; }
    void OnAwake(Bag bag);
}
```

### Concrete Implementations

| Class | File | Title | Description |
|-------|------|-------|-------------|
| `BagList` | `Classes/Bag/Bags/BagList.cs` | List | Vertical list layout |
| `BagGrid` | `Classes/Bag/Bags/BagGrid.cs` | Grid | Grid layout, items can span multiple cells |

Both inherit from `TBag` and provide their own `Shape` and `Content` implementations.

---

## 5. Shape System (IBagShape)

**File:** `Classes/Bag/Shapes/IBagShape.cs`

```csharp
public interface IBagShape
{
    int MaxWidth { get; }
    int MaxHeight { get; }
    int MaxWeight { get; }
    bool HasInfiniteWidth { get; }
    bool HasInfiniteHeight { get; }
    bool CanIncreaseWidth { get; }
    bool CanDecreaseWidth { get; }
    bool CanIncreaseHeight { get; }
    bool CanDecreaseHeight { get; }
    event Action EventChange;
    void OnAwake(Bag bag);
    void OnLoad(TokenBagShape tokenBagShape);
    bool IncreaseWidth(int numColumns);
    bool DecreaseWidth(int numColumns);
    bool IncreaseHeight(int numRows);
    bool DecreaseHeight(int numRows);
}
```

### Abstract Base: TBagShape

**File:** `Classes/Bag/Shapes/TBagShape.cs`

Provides common `OnAwake`, `OnLoad`, and `ExecuteEventChange()`.

### Weight Support: TBagShapeWithWeight

**File:** `Classes/Bag/Shapes/TBagShapeWithWeight.cs`

Adds optional `m_HasMaxWeight` and `m_MaxWeight` property.

| Property | Type | Description |
|----------|------|-------------|
| `HasMaxWeight` | `bool` | Whether weight limit is enforced |
| `MaxWeight` | `int` | Max weight value (from property, or int.MaxValue) |

### Concrete Shape Implementations

**BagShapeList** (`Classes/Bag/Shapes/BagShapeList.cs`)
- `MaxWidth` = 1 (always single column)
- `MaxHeight` = configurable or infinite
- Can increase height, not width

**BagShapeGrid** (`Classes/Bag/Shapes/BagShapeGrid.cs`)
- `MaxWidth` / `MaxHeight` = configurable dimensions
- Can increase both width and height

---

## 6. Content System (IBagContent)

**File:** `Classes/Bag/Content/IBagContent.cs`

Central item storage API:

```csharp
public interface IBagContent
{
    List<Cell> CellList { get; }
    List<Bucket> RuntimeItemsClone { get; }
    bool CellsAsChunks { get; }
    int CurrentWeight { get; }
    int CountWithStack { get; }
    int CountWithoutStack { get; }

    event Action EventChange;
    event Action<RuntimeItem> EventUse;
    event Action<RuntimeItem> EventAdd;
    event Action<RuntimeItem> EventRemove;

    // Checkers
    bool IsAvailable(Vector2Int position, Vector2Int size);
    bool CanAdd(RuntimeItem runtimeItem, bool allowStack);
    bool CanAddType(Item item, bool allowStack);
    bool CanMove(Vector2Int positionA, Vector2Int positionB, bool allowStack);
    bool Contains(IdString runtimeItemID);
    bool Contains(RuntimeItem runtimeItem);
    bool ContainsType(Item item, int amount);

    // Getters
    RuntimeItem FindRuntimeItem(Item item);
    RuntimeItem GetRuntimeItem(IdString runtimeItemID);
    Cell GetContent(Vector2Int position);
    Vector2Int FindPosition(IdString runtimeItemID);
    Vector2Int FindStartPosition(Vector2Int position);
    Cell[] GetTypes(Item item);
    int CountType(Item item);
    int CountFreeSpaces();

    // Setters
    bool Move(Vector2Int positionA, Vector2Int positionB, bool allowStack);
    bool Add(RuntimeItem runtimeItem, Vector2Int position, bool allowStack);
    Vector2Int Add(RuntimeItem runtimeItem, bool allowStack);
    RuntimeItem AddType(Item item, Vector2Int position, bool allowStack);
    RuntimeItem AddType(Item item, bool allowStack);
    RuntimeItem Remove(Vector2Int position);
    RuntimeItem Remove(RuntimeItem runtimeItem);
    RuntimeItem RemoveType(Item item);
    bool Combine(Vector2Int positionA, Vector2Int positionB);
    void Sort(Func<int, int, int> comparison);
    bool Use(RuntimeItem runtimeItem);
    bool Use(Vector2Int position);
    GameObject Drop(RuntimeItem runtimeItem, Vector3 point);
    GameObject[] Drop(Vector2Int position, int maxAmount, Vector3 point);
}
```

### Abstract Base: TBagContent

**File:** `Classes/Bag/Content/TBagContent.cs`

Provides shared logic:
- `CountWithStack` / `CountWithoutStack` / `CurrentWeight` — computed from `CellList`
- `FindRuntimeItem()` / `GetTypes()` / `CountType()` — iterate `CellList`
- `Use()` — checks CanUse, runs Use, optionally consumes
- `Drop()` — removes and instantiates world prefab
- `Combine()` — iterates all items to find a 2-ingredient recipe match
- `OnAwake()` / `OnLoad()` — lifecycle

### Cell

**File:** `Classes/Bag/Content/Cell.cs`

Represents a single inventory cell with linked-list stacking:

| Property | Description |
|----------|-------------|
| `Count` | Total items in this cell (root + stack) |
| `CountRemaining` | How many more can stack |
| `Item` | The Item type of the root runtime item |
| `RootRuntimeItem` | Bottom (first) item in the stack |
| `Available` | True if cell is empty |
| `Weight` | Total weight of all stacked items |
| `List` | List of all runtime item IDs in the cell |

Key methods: `CanStack()`, `Add()`, `Peek()`, `Pop()`, `Remove()`, `Contains()`, `ContainsType()`.

### Bucket

**File:** `Classes/Bag/Content/Bucket.cs`

A serializable wrapper for `RuntimeItem[]`, used for save/load token serialization.

---

## 7. Equipment System (IBagEquipment)

**File:** `Classes/Bag/Equipment/IBagEquipment.cs`

```csharp
public interface IBagEquipment
{
    int Count { get; }
    event Action<RuntimeItem, int> EventChange;
    event Action<RuntimeItem, int> EventEquip;
    event Action<RuntimeItem, int> EventUnequip;

    void OnAwake(Bag bag);
    void OnLoad(TokenBagEquipment tokenBagEquipment);

    string GetSlotBaseName(int equipmentSlotIndex);
    IdString GetSlotBaseID(int equipmentSlotIndex);
    IdString GetSlotRootRuntimeItemID(int equipmentSlotIndex);
    int GetEquippedIndex(RuntimeItem runtimeItem);
    bool IsEquipped(RuntimeItem runtimeItem);
    bool IsEquippedType(Item item);
    bool CanEquip(RuntimeItem runtimeItem);
    bool CanEquip(RuntimeItem runtimeItem, int slot);
    bool CanEquipToIndex(RuntimeItem runtimeItem, int index);
    bool CanEquipType(Item item);
    Task<bool> Equip(RuntimeItem runtimeItem);
    Task<bool> Equip(RuntimeItem runtimeItem, int slot);
    Task<bool> EquipToIndex(RuntimeItem runtimeItem, int index);
    Task<bool> Unequip(RuntimeItem runtimeItem);
    Task<bool> UnequipFromIndex(int index);
    Task<bool> UnequipType(IdString itemID, int slot);
    bool AttachTo(RuntimeItem runtimeItem, RuntimeItem attachment);
    bool AttachTo(RuntimeItem runtimeItem, RuntimeItem attachment, IdString socketID);
    RuntimeItem DetachFrom(RuntimeItem runtimeItem, RuntimeItem detachment);
    RuntimeItem DetachFrom(RuntimeItem runtimeItem, IdString socketID);
}
```

### Implementation: BagEquipment

**File:** `Classes/Bag/Equipment/BagEquipment.cs`

- Maintains a `Dictionary<IdString, List<int>>` mapping base item IDs to slot indices
- `EquipmentRuntime` dictionary tracks per-slot equipped items
- `EquipmentRuntimeSlot.Equip()` / `Unequip()` handle attaching/removing the visual prefab to/from the character's bones
- Socket attach/detach flows through equipment to handle re-equipping

### EquipmentRuntimeSlot

**File:** `Classes/Bag/Equipment/EquipmentRuntimeSlot.cs`

| Property | Description |
|----------|-------------|
| `IsEquipped` | Whether this slot has an equipped item |
| `RootRuntimeItemIDEquipped` | The runtime ID of the equipped item |

`Equip()` attaches the equip prefab to the character (via `Character.Props.AttachPrefab` or direct transform parenting). `Unequip()` removes it.

---

## 8. Cooldown System (IBagCooldowns)

**File:** `Classes/Bag/Cooldown/IBagCooldown.cs`

```csharp
public interface IBagCooldowns
{
    Cooldowns Cooldowns { get; }
    void OnAwake(Bag bag);
    void OnLoad(TokenBagCooldowns tokenBagCooldowns);
    Cooldown GetCooldown(Item item);
    void SetCooldown(Item item, Args args);
    void ResetCooldown(Item item);
    void ClearCooldowns();
}
```

### Cooldown

**File:** `Classes/Bag/Cooldown/Cooldown.cs`

| Property | Description |
|----------|-------------|
| `StartTime` | When cooldown started |
| `Duration` | How long it lasts |
| `IsReady` | `Time.time >= StartTime + Duration` |
| `Completion` | 0–1 normalized progress |
| `RemainingTime` | Seconds remaining |

Custom serialization via `ISerializationCallbackReceiver`.

### BagCooldowns

**File:** `Classes/Bag/Cooldown/BagCooldown.cs`

Dictionary of `Item.ID → Cooldown`. Set on item use, checked before CanUse.

---

## 9. Wealth / Currency System (IBagWealth)

**File:** `Classes/Bag/Wealth/IBagWealth.cs`

```csharp
public interface IBagWealth
{
    List<IdString> List { get; }
    event Action<IdString, int, int> EventChange;
    void OnLoad(TokenBagWealth tokenBagWealth);
    int Get(Currency currency);
    int Get(IdString currencyID);
    void Set(Currency currency, int value);
    void Set(IdString currencyID, int value);
    void Add(Currency currency, int value);
    void Add(IdString currencyID, int value);
    void Subtract(Currency currency, int value);
    void Subtract(IdString currencyID, int value);
}
```

### BagWealth

**File:** `Classes/Bag/Wealth/BagWealth.cs`

Uses `BagWealthMap` (a `TSerializableDictionary<IdString, int>`) internally. `EventChange` provides `(currencyID, prevAmount, newAmount)`.

---

## 10. Stock (Initial Content)

**File:** `Classes/Stock/Stock.cs`

```csharp
[Serializable]
public class Stock
{
    [SerializeReference] private StockData[] m_Stock;
    [SerializeReference] private WealthData[] m_Wealth;
}
```

### StockData

**File:** `Classes/Stock/StockData.cs`

| Field | Type | Description |
|-------|------|-------------|
| `m_Item` | `Item` | The item to add |
| `m_Amount` | `int` | Number to add |

### WealthData

**File:** `Classes/Stock/WealthData.cs`

| Field | Type | Description |
|-------|------|-------------|
| `m_Currency` | `Currency` | Currency type |
| `m_Amount` | `int` | Starting amount |

---

## 11. Settings & Catalogue

### InventoryRepository

**File:** `Settings/InventoryRepository.cs`

```csharp
public class InventoryRepository : TRepository<InventoryRepository>
```

A settings singleton with `RepositoryID = "inventory.general"`.  
Contains the `Catalogue` of all registered items.

Access via: `Settings.From<InventoryRepository>()` or `InventoryRepository.Get`.

### Catalogue

**File:** `Settings/Classes/Catalogue.cs`

```csharp
[Serializable]
public class Catalogue
{
    [SerializeField] private Item[] m_Items;
    public Item[] List => this.m_Items;
    public Item Get(IdString itemID) { ... }
    internal void Set(Item[] items) { ... }
}
```

Lazy-initializes a dictionary lookup. Used by `RuntimeItem.Item` to resolve `Item` from `ItemID`.

### InventorySettings

**File:** `Settings/InventorySettings.cs`

The asset repository wrapper that surfaces in Project Settings.

```csharp
public class InventorySettings : AssetRepository<InventoryRepository>
{
    public override IIcon Icon => new IconItem(ColorTheme.Type.TextLight);
    public override string Name => "Inventory";
}
```

---

## 12. Memory / Save System

### MemoryBag

**File:** `Classes/Memories/MemoryBag.cs`

A `Memory` implementation that remembers bag state:

```csharp
[Title("Bag")]
[Category("Inventory/Bag")]
public class MemoryBag : Memory
{
    [SerializeField] private bool m_Shape = true;
    [SerializeField] private bool m_Items = true;
    [SerializeField] private bool m_Wealth = true;
    [SerializeField] private bool m_Equipment = true;
    [SerializeField] private bool m_Cooldowns = true;
}
```

### TokenBag

**File:** `Classes/Memories/TokenBag.cs`

Composite token containing all sub-tokens:

| Sub-Token | Type | Stores |
|-----------|------|--------|
| `TokenBagShape` | `TokenBagShape` | Shape dimensions |
| `TokenBagItems` | `TokenBagItems` | All runtime items (buckets of RuntimeItems) |
| `TokenBagWealth` | `TokenBagWealth` | Currency amounts |
| `TokenBagEquipment` | `TokenBagEquipment` | Equipped item IDs per slot |
| `TokenBagCooldowns` | `TokenBagCooldowns` | Per-item cooldown state |

---

## 13. Helper Types

### AnyOrBag

**File:** `Classes/Helpers/AnyOrBag.cs`

A filtering helper: either "any bag" or "specific bag". Used in VS events/conditions.

| Method | Description |
|--------|-------------|
| `Any` | True if no filter |
| `Match(Bag, Args)` | True if matches |
| `Get(Args)` / `Get(GameObject)` | Resolves the target bag |

### AnyOrItem

**File:** `Classes/Helpers/AnyOrItem.cs`

Same pattern for items: "any item" or "specific item type".

| Method | Description |
|--------|-------------|
| `Any` | True if no filter |
| `Match(Item, Args)` | True if matches (uses `InheritsFrom`) |
| `Get(Args)` / `Get(GameObject)` | Resolves the target item |

---

## 14. Variables (Visual Scripting)

Located in `Variables/`:

| File | Type | Description |
|------|------|-------------|
| `ValueItem.cs` | `ValueItem` | VS variable holding an `Item` reference |
| `ValueLootTable.cs` | `ValueLootTable` | VS variable holding a `LootTable` reference |
| `ValueRuntimeItem.cs` | `ValueRuntimeItem` | VS variable holding a `RuntimeItem` reference |

---

## 15. Icons (Editor)

Located in `Icons/`:

| File | Type |
|------|------|
| `IconBag.cs` | Bag |
| `IconCoin.cs` | Coin |
| `IconCooldown.cs` | Cooldown |
| `IconCraft.cs` | Crafting |
| `IconCurrency.cs` | Currency |
| `IconEquipment.cs` | Equipment |
| `IconIngredient.cs` | Ingredient |
| `IconItem.cs` | Item |
| `IconLoot.cs` | Loot |
| `IconMerchant.cs` | Merchant |
| `IconProperty.cs` | Property |
| `IconSocket.cs` | Socket |

---

## 16. Bag Skins

### BagSkin

**File:** `ScriptableObjects/BagSkin.cs`

```csharp
[CreateAssetMenu(fileName = "Bag Skin", menuName = "Game Creator/Developer/Inventory/Bag Skin")]
public class BagSkin : TSkin<GameObject>
```

Validates the prefab contains a `TBagUI` component and that the bag type matches via `MatchType(Type)`.

### MerchantSkin

**File:** `ScriptableObjects/MerchantSkin.cs`

Same pattern, validates `MerchantUI` component.

### TinkerSkin

**File:** `ScriptableObjects/TinkerSkin.cs`

Same pattern, validates `TinkerUI` component. Also provides `OpenUI()` method which instantiates the tinker UI.
