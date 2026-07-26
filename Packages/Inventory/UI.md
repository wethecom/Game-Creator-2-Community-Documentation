# GameCreator Inventory — UI Components

**Namespace:** `GameCreator.Runtime.Inventory.UnityUI`  
**Source Root:** `Packages/Inventory/Runtime/UI/UnityUI/`

---

## 1. UI Architecture

```
UnityUI/
├── Classes/         # Reusable UI logic components
│   ├── CellContentUI.cs          # Content cell display
│   ├── CellMerchantUI.cs         # Merchant-specific cell display
│   ├── ItemUI.cs                 # Item display
│   ├── RuntimeItemUI.cs          # Runtime item display (properties, sockets)
│   ├── TinkerCraftingUI.cs       # Crafting UI logic
│   ├── TinkerDismantlingUI.cs    # Dismantling UI logic
│   ├── TItemUI.cs                # Abstract item UI
│   └── TTinkerUI.cs              # Abstract tinker UI
│
├── Components/     # MonoBehaviour UI components
│   ├── BagCellUI.cs, BagGridUI.cs, BagListUI.cs, BagListUITab.cs
│   ├── BagEquipUI.cs, BagWealthUI.cs, BagWeightUI.cs
│   ├── CoinUI.cs, PriceUI.cs, PropertyUI.cs, SocketUI.cs
│   ├── CraftingIngredientUI.cs, CraftingItemUI.cs
│   ├── DismantlingIngredientUI.cs, DismantlingItemUI.cs
│   ├── MerchantUI.cs
│   ├── SelectedCellUI.cs
│   ├── TBagUI.cs (abstract base)
│   ├── TinkerUI.cs
│   ├── TooltipBagCellUI.cs, TooltipDragUI.cs, TooltipSocketUI.cs
│   └── TTooltipUI.cs, TTinkerIngredientUI.cs, TTinkerItemUI.cs
│
└── Enums/
    └── CellCorner.cs
```

---

## 2. Core Abstract Components

### TBagUI (Abstract)

**File:** `Components/TBagUI.cs`

```csharp
public abstract class TBagUI : MonoBehaviour
```

Base class for bag display UIs (list and grid variants).

#### Static Fields

| Field | Type | Description |
|-------|------|-------------|
| `IsOpen` | `bool` | Whether any bag UI is currently open |
| `LastBagOpened` | `Bag` | The last bag opened via UI |
| `LastBagUIOpened` | `TBagUI` | The last TBagUI instance opened |
| `TransferAmount` | `EnumTransferAmount` | Current transfer amount mode (One / Stack) |
| `DropAmount` | `EnumDropAmount` | Current drop amount mode (One / Stack) |
| `SplitAmount` | `EnumSplitAmount` | Current split amount mode (One / Half) |

#### Enums

| Enum | Values |
|------|--------|
| `EnumDropAmount` | `One`, `Stack` |
| `EnumTransferAmount` | `One`, `Stack` |
| `EnumSplitAmount` | `One`, `Half` |

#### Properties

| Property | Description |
|----------|-------------|
| `Bag` | The currently displayed bag |
| `MerchantUI` | Parent MerchantUI, if in merchant mode |
| `CanDropOutside` | Whether dragging outside drops items |
| `MaxDropDistance` | Max distance for dropping |
| `FilterByParent` | Item filter (for crafting lists) |
| `ExpectedBagType` | Abstract: the expected TBag type (List or Grid) |

#### Events

| Event | Description |
|-------|-------------|
| `EventOpen` (static) | Any bag UI opened |
| `EventClose` (static) | Any bag UI closed |
| `EventRefreshUI` (instance) | UI refreshed |
| `EventDragBegin / Update / End` | Drag events |

#### Key Methods

| Method | Description |
|--------|-------------|
| `OpenUI(Bag, MerchantUI)` | Opens UI for a bag, optionally in merchant context |
| `RefreshUI()` | Triggers UI refresh |
| `ChangeBag(Bag, bool)` | Switches to a different bag |

#### Drag & Drop Support

- `CandidateDropPositions` — list of potential drop positions
- `CandidateDropValid` — whether the current drop candidate is valid
- Internal `UpdateCandidateDrop()` calculates valid placement for dragged items considering bag bounds

---

## 3. Concrete Bag UIs

### BagGridUI

**File:** `Components/BagGridUI.cs`

Displays items in a 2D grid. Items can span multiple cells based on their `Shape.Width` and `Shape.Height`.

### BagListUI

**File:** `Components/BagListUI.cs`

Displays items in a vertical list (single column). Each item occupies one row.

### BagListUITab

**File:** `Components/BagListUITab.cs`

A tabbed variant of the list UI for filtering by item type.

---

## 4. Cell Rendering

### BagCellUI

**File:** `Components/BagCellUI.cs`

Represents a single inventory cell in the UI. Handles selection, drag, and drop events.

### SelectedCellUI

**File:** `Components/SelectedCellUI.cs`

Displays details of the currently selected cell.

### BagEquipUI

**File:** `Components/BagEquipUI.cs`

Displays equipped items for each equipment slot.

---

## 5. Merchant UI

### MerchantUI

**File:** `Components/MerchantUI.cs`

```csharp
[AddComponentMenu("Game Creator/UI/Inventory/Merchant UI")]
public class MerchantUI : MonoBehaviour
```

#### Static Fields

| Field | Description |
|-------|-------------|
| `LastBagMerchant` | Last merchant bag opened |
| `LastBagClient` | Last client bag opened |
| `LastMerchantUIOpened` | Last MerchantUI game object |
| `IsOpen` | Whether any merchant UI is open |

#### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_MerchantBagUI` | `TBagUI` | The merchant's bag UI panel |
| `m_ClientBagUI` | `TBagUI` | The client's bag UI panel |
| `m_OnBuy` | `InstructionList` | Instructions run when client buys from merchant |
| `m_OnSell` | `InstructionList` | Instructions run when client sells to merchant |

**OpenUI(Merchant, Bag clientBag):** Opens both merchant and client bag panels, subscribes to buy/sell events.

---

## 6. Tinker UI (Crafting & Dismantling)

### TinkerUI

**File:** `Components/TinkerUI.cs`

```csharp
[AddComponentMenu("Game Creator/UI/Inventory/Tinker UI")]
public class TinkerUI : MonoBehaviour
```

#### Static Fields

| Field | Description |
|-------|-------------|
| `LastBagTinkerInput` | Last input bag |
| `LastBagTinkerOutput` | Last output bag |
| `LastTinkerUIOpened` | Last TinkerUI game object |
| `IsOpen` | Whether any tinker UI is open |

#### Serialized Fields

| Field | Type | Description |
|-------|------|-------------|
| `m_CraftingUI` | `TinkerCraftingUI` | Crafting panel logic |
| `m_DismantlingUI` | `TinkerDismantlingUI` | Dismantling panel logic |

**OpenUI(Bag input, Bag output, Item filter):** Opens the tinker interface linking input/output bags.

---

## 7. Tinker Sub-UI

### TTinkerUI (Abstract)

**File:** `Classes/TTinkerUI.cs`

Base for crafting/dismantling panels.

### TinkerCraftingUI

**File:** `Classes/TinkerCraftingUI.cs`

Displays craftable items from input bag contents. Filters by `FilterByParent` and checks `Crafting.CanCraft` / `Crafting.EnoughCraftingIngredients`.

### TinkerDismantlingUI

**File:** `Classes/TinkerDismantlingUI.cs`

Displays dismantlable items from input bag. Checks `Crafting.CanDismantle`.

### TTinkerItemUI (Abstract)

**File:** `Classes/TTinkerItemUI.cs`

Base for individual item display in crafting/dismantling lists.

### CraftingItemUI / CraftingIngredientUI

**Files:** `Components/CraftingItemUI.cs`, `Components/CraftingIngredientUI.cs`

Display a crafting recipe and its required ingredients.

### DismantlingItemUI / DismantlingIngredientUI

**Files:** `Components/DismantlingItemUI.cs`, `Components/DismantlingIngredientUI.cs`

Display a dismantlable item and its potential output ingredients.

---

## 8. Item & Property UI

### ItemUI

**File:** `Components/ItemUI.cs`

Displays item name, description, sprite, color.

### RuntimeItemUI

**File:** `Classes/RuntimeItemUI.cs`

Displays runtime item properties and sockets.

### PropertyUI

**File:** `Components/PropertyUI.cs`

Displays individual properties (icon, number, text) with visibility/hide rules.

### SocketUI

**File:** `Components/SocketUI.cs`

Displays socket state and attached items.

---

## 9. Tooltip System

### TTooltipUI (Abstract)

**File:** `Components/TTooltipUI.cs`

Base class for tooltip displays.

### TooltipBagCellUI

**File:** `Components/TooltipBagCellUI.cs`

Shows item details on hover/selection.

### TooltipSocketUI

**File:** `Components/TooltipSocketUI.cs`

Shows socket details on hover.

### TooltipDragUI

**File:** `Components/TooltipDragUI.cs`

Shows drag preview.

### BagCellUITooltip / BagCellUITooltipSelected

**Files:** `Classes/BagCellUITooltip.cs`, `Classes/BagCellUITooltipSelected.cs`

Tooltip logic for bag cells.

---

## 10. Currency & Wealth UI

### CoinUI

**File:** `Components/CoinUI.cs`

Displays a single coin denomination.

### BagWealthUI

**File:** `Components/BagWealthUI.cs`

Displays all wealth (all currencies) for a bag.

### CurrencyUI / WealthUI

**Files:** `Components/CurrencyUI.cs`, `Components/WealthUI.cs`

General currency display components.

### PriceUI

**File:** `Components/PriceUI.cs`

Displays the price of an item in merchant context.

---

## 11. Helper UI Components

| Component | File | Purpose |
|-----------|------|---------|
| `BagWeightUI` | `Components/BagWeightUI.cs` | Shows current/total weight |
| `BagDragHelper` | `Classes/BagDragHelper.cs` | Drag-and-drop logic |
| `BagDropHelper` | `Classes/BagDropHelper.cs` | Drop validation |
| `BagSortUI` | `Classes/BagSortUI.cs` | Sort UI controls |
| `BagCellUIRoot` | `Classes/BagCellUIRoot.cs` | Root component for cell containers |
| `FilterBag` | `Enums/FilterBag.cs` | Bag filter options |
| `SortBag` | `Enums/SortBag.cs` | Sort options |
| `CellCorner` | `Enums/CellCorner.cs` | Corner index enum for grid cells |
| `CellContentUI` | `Classes/CellContentUI.cs` | Content display for a cell |
| `CellMerchantUI` | `Classes/CellMerchantUI.cs` | Merchant context cell display |

---

## 12. UI Events (Visual Scripting Wiring)

The UI components declare and fire the following static events consumable by Visual Scripting:

| Event | Fired By | Description |
|-------|----------|-------------|
| `TBagUI.EventOpen` | TBagUI.OnEnable | Bag UI opened |
| `TBagUI.EventClose` | TBagUI.OnDisable | Bag UI closed |
| `MerchantUI.EventOpen` | MerchantUI.OnEnable | Merchant UI opened |
| `MerchantUI.EventClose` | MerchantUI.OnDisable | Merchant UI closed |
| `TinkerUI.EventOpen` | TinkerUI.OnEnable | Tinker UI opened |
| `TinkerUI.EventClose` | TinkerUI.OnDisable | Tinker UI closed |
