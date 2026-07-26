# GameCreator Inventory — Merchant & Loot Systems

**Namespace:** `GameCreator.Runtime.Inventory`

---

## 1. Merchant Component

**File:** `Components/Merchant.cs`

```csharp
[AddComponentMenu("Game Creator/Inventory/Merchant")]
[DisallowMultipleComponent]
public class Merchant : MonoBehaviour
```

The merchant trading component. Handles buy/sell transactions between a merchant bag and a client bag.

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_Info` | `MerchantInfo` | Name and description |
| `m_InfiniteCurrency` | `bool` | If true, merchant never runs out of currency |
| `m_InfiniteStock` | `bool` | If true, items are not removed from merchant stock |
| `m_AllowBuyBack` | `bool` | If true, sold items go into merchant's inventory |
| `m_SellNicheType` | `bool` | If true, merchant only buys items of a specific type |
| `m_SellType` | `Item` | The specific item type the merchant buys (when niche is enabled) |
| `m_BuyRate` | `PropertyGetDecimal` | Multiplier for items sold *to* client (e.g., 1.0 = full price) |
| `m_SellRate` | `PropertyGetDecimal` | Multiplier for items bought *from* client (e.g., 0.5 = half price) |
| `m_Bag` | `PropertyGetGameObject` | The merchant's bag |
| `m_SkinUI` | `MerchantSkin` | UI skin prefab |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Name` | `string` | Resolved merchant name |
| `Description` | `string` | Resolved merchant description |
| `Bag` | `Bag` | The merchant's bag component |
| `SkinUI` | `MerchantUI` | The instantiated UI |

### Static Fields

| Field | Description |
|-------|-------------|
| `LastItemBought` | Last item the merchant sold to client |
| `LastItemSold` | Last item the merchant bought from client |

### Events

| Event | Description |
|-------|-------------|
| `EventBuyAny` (static) | Fired on any merchant buy |
| `EventSellAny` (static) | Fired on any merchant sell |
| `EventBuy` (instance) | Fired when this merchant buys from client |
| `EventSell` (instance) | Fired when this merchant sells to client |
| `EventOpenUI` | Fired when merchant UI opens |
| `EventCloseUI` | Fired when merchant UI closes |

### Transaction Methods

#### CanBuyFromClient

Checks if the merchant can purchase an item from the client:

1. Item's `CanSellToMerchant` must be true
2. Client bag must contain the item
3. Item must not be equipped
4. If `m_SellNicheType`, item must inherit from `m_SellType`
5. If not `m_InfiniteCurrency`, merchant must have enough wealth
6. Merchant bag must have space

#### CanSellToClient

Checks if the merchant can sell an item to the client:

1. Item's `CanBuyFromMerchant` must be true
2. Merchant bag must contain the item
3. Item must not be equipped by merchant
4. Client must have enough wealth for the item
5. Client bag must have space

#### BuyFromClient

Executes a merchant purchase:

1. Calls `CanBuyFromClient`
2. Removes item from client bag
3. Subtracts price from merchant (if not infinite)
4. Adds price to client
5. If `m_AllowBuyBack`, adds item to merchant bag
6. Fires events

#### SellToClient

Executes a merchant sale:

1. Calls `CanSellToClient`
2. Subtracts price from client wealth
3. Adds price to merchant (if not infinite)
4. If `m_InfiniteStock`, adds a new instance of the item to client
5. Otherwise, moves the existing item from merchant to client
6. Fires events

#### Pricing

| Method | Description |
|--------|-------------|
| `GetSellPrice(RuntimeItem, Bag clientBag)` | `Floor(item.Price * m_SellRate)` — price merchant pays to client |
| `GetBuyPrice(RuntimeItem, Bag clientBag)` | `Floor(item.Price * m_BuyRate)` — price client pays to merchant |

### UI Flow

**OpenUI(Bag clientBag):** Checks no other inventory UI is open → instantiates skin → calls `MerchantUI.OpenUI(this, clientBag)`.

**CloseUI():** Closes the merchant UI.

---

## 2. MerchantInfo

**File:** `Classes/Merchant/MerchantInfo.cs`

```csharp
[Serializable]
public class MerchantInfo
{
    public PropertyGetString m_Name = new PropertyGetString("Merchant");
    public PropertyGetString m_Description = GetStringTextArea.Create("Buys and sells goods");
    
    public string GetName(GameObject gameObject);
    public string GetDescription(GameObject gameObject);
}
```

---

## 3. MerchantSkin

**File:** `ScriptableObjects/MerchantSkin.cs`

```csharp
[CreateAssetMenu(fileName = "Merchant Skin", menuName = "Game Creator/Developer/Inventory/Merchant Skin")]
public class MerchantSkin : TSkin<GameObject>
```

Validates the prefab has a `MerchantUI` component.

---

## 4. Loot Table System

### LootTable (ScriptableObject)

**File:** `ScriptableObjects/LootTable.cs`

```csharp
[CreateAssetMenu(fileName = "Loot Table", menuName = "Game Creator/Inventory/Loot Table")]
public class LootTable : ScriptableObject
```

Defines a weighted random loot table.

### Static Fields

| Field | Description |
|-------|-------------|
| `LastLooted` | The `LastLoot` from the most recent `Run()` call |

### Events

| Event | Description |
|-------|-------------|
| `EventLoot(LootTable, Bag)` | Fired when loot is generated |

### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_NoDropRate` | `int` | Weight for "nothing drops" |
| `m_LootList` | `LootList` | List of weighted loot entries |

### Properties

| Property | Description |
|----------|-------------|
| `NoDropRate` | No-drop weight |
| `Loot` | Array of `Loot` entries |
| `TotalRate` | Sum of no-drop + all loot rates |

### Public Methods

#### Run(Bag outputBag)

1. Builds a sorted list of all loot chances (including no-drop)
2. Picks a random number between 0 and `TotalRate`
3. Iterates chances in descending rate order:
   - If random < rate → that entry is selected
   - Otherwise subtracts rate and continues
4. On item match: adds `Amount` copies via `outputBag.Content.AddType()`
5. On currency match: adds amount via `outputBag.Wealth.Add()`
6. Returns true if any item/currency was added

---

## 5. Loot

**File:** `Classes/Loot/Loot.cs`

```csharp
[Serializable]
public class Loot : TPolymorphicItem<Loot>
{
    public int Rate { get; }           // Drop weight
    public bool IsItem { get; }        // Loot type is Item
    public bool IsCurrency { get; }    // Loot type is Currency
    public Item Item { get; }          // The item (if IsItem)
    public Currency Currency { get; }  // The currency (if IsCurrency)
    public int Amount { get; }         // Resolved amount (constant or random range)
}
```

Supports constant or random-range amounts.

---

## 6. LootList

**File:** `Classes/Loot/LootList.cs`

```csharp
[Serializable]
public class LootList
{
    [SerializeField] private Loot[] m_List = new Loot[0];
    public Loot[] List => this.m_List;
}
```

---

## 7. LastLoot

**File:** `Classes/Loot/LastLoot.cs`

```csharp
public class LastLoot
{
    public LootTable LootTable { get; }
    public RuntimeItem RuntimeItem { get; }
    public Currency Currency { get; }
    public int Amount { get; }
    public bool IsItem => this.RuntimeItem != null;
    public bool IsCurrency => this.Currency != null;
}
```

Tracks the result of a loot table roll for use in Visual Scripting events/conditions.

---

## 8. TinkerSkin

**File:** `ScriptableObjects/TinkerSkin.cs`

```csharp
[CreateAssetMenu(fileName = "Tinker Skin", menuName = "Game Creator/Developer/Inventory/Tinker Skin")]
public class TinkerSkin : TSkin<GameObject>
```

Provides `OpenUI(Bag input, Bag output, Item filterItem = null)` to instantiate and open the Tinker (crafting/dismantling) UI.
