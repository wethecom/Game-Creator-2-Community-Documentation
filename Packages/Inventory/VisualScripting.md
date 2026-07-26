# GameCreator Inventory — Visual Scripting Integration

**Namespace:** `GameCreator.Runtime.Inventory`  
**Source Root:** `Packages/Inventory/Runtime/VisualScripting/`

---

## 1. Conditions

Located in `VisualScripting/Conditions/`

### Inventory Conditions

| Condition | File | Description |
|-----------|------|-------------|
| `ConditionInventoryCanCraft` | `ConditionInventoryCanCraft.cs` | Checks if an item can be crafted |
| `ConditionInventoryCanEquip` | `CanEquip.cs` | Checks if an item can be equipped |
| `ConditionInventoryHasBag` | `HasBag.cs` | Checks if a GameObject has a Bag component |
| `ConditionInventoryHasCurrency` | `HasCurrency.cs` | Checks if a bag has enough currency |
| `ConditionInventoryHasEnchantment` | `HasEnchantment.cs` | Checks if an item has a specific enchantment |
| `ConditionInventoryHasItem` | `HasItem.cs` | Checks if a bag contains an item type |
| `ConditionInventoryHasItemEquipped` | `HasItemEquipped.cs` | Checks if a specific item is equipped |
| `ConditionInventoryHasItemInRuntimeItem` | `HasItemInRuntimeItem.cs` | Checks if a RuntimeItem is in a bag |
| `ConditionInventoryHasLoot` | `HasLoot.cs` | Checks if a loot table was looted |
| `ConditionInventoryHasWeapon` | `HasWeapon.cs` | Checks if a weapon is equipped |
| `ConditionInventoryIsBagEmpty` | `IsBagEmpty.cs` | Checks if a bag is empty |
| `ConditionInventoryIsItemFavorite` | `IsItemFavorite.cs` | Checks if an item is favorited |
| `ConditionInventoryIsItemFavoriteRuntimeItem` | `IsItemFavoriteRuntimeItem.cs` | Checks if a RuntimeItem is favorited |

### UI Conditions

| Condition | File | Description |
|-----------|------|-------------|
| `ConditionInventoryOpenBag` | `UI/ConditionInventoryOpenBag.cs` | Checks if bag UI is open |
| `ConditionInventoryOpenContainer` | `UI/OpenContainer.cs` | Checks if container UI is open |
| `ConditionInventoryOpenCraft` | `UI/OpenCraft.cs` | Checks if crafting UI is open |
| `ConditionInventoryOpenMerchant` | `UI/OpenMerchant.cs` | Checks if merchant UI is open |
| `ConditionInventoryOpenTinker` | `UI/OpenTinker.cs` | Checks if tinker UI is open |

---

## 2. Events

Located in `VisualScripting/Events/`

### Inventory Events

| Event | File | Description |
|-------|------|-------------|
| `EventInventoryOnAddItem` | `EventInventoryOnAddItem.cs` | Fired when an item is added to a bag |
| `EventInventoryOnBagClose` | `OnBagClose.cs` | Fired when a bag is closed |
| `EventInventoryOnBagOpen` | `OnBagOpen.cs` | Fired when a bag is opened |
| `EventInventoryOnBuyItem` | `OnBuyItem.cs` | Fired when an item is bought from a merchant |
| `EventInventoryOnCraftItem` | `OnCraftItem.cs` | Fired when an item is crafted |
| `EventInventoryOnDropItem` | `OnDropItem.cs` | Fired when an item is dropped |
| `EventInventoryOnEquipItem` | `OnEquipItem.cs` | Fired when an item is equipped |
| `EventInventoryOnRemoveItem` | `OnRemoveItem.cs` | Fired when an item is removed from a bag |
| `EventInventoryOnSellItem` | `OnSellItem.cs` | Fired when an item is sold to a merchant |
| `EventInventoryOnSmeltItem` | `OnSmeltItem.cs` | Fired when an item is smelted/dismantled |
| `EventInventoryOnSocketItem` | `OnSocketItem.cs` | Fired when an item is socketed |
| `EventInventoryOnUnequipItem` | `OnUnequipItem.cs` | Fired when an item is unequipped |
| `EventInventoryOnUnsocketItem` | `OnUnsocketItem.cs` | Fired when an item is unsocketed |
| `EventInventoryOnUseItem` | `OnUseItem.cs` | Fired when an item is used |

### UI Events

| Event | File | Description |
|-------|------|-------------|
| `EventInventoryOnCloseBag` | `UI/EventInventoryOnCloseBag.cs` | Fired when bag UI closes |
| `EventInventoryOnOpenBag` | `UI/OpenBag.cs` | Fired when bag UI opens |
| `EventInventoryOnCloseContainer` | `UI/CloseContainer.cs` | Fired when container UI closes |
| `EventInventoryOnOpenContainer` | `UI/OpenContainer.cs` | Fired when container UI opens |
| `EventInventoryOnCloseCraft` | `UI/CloseCraft.cs` | Fired when crafting UI closes |
| `EventInventoryOnOpenCraft` | `UI/OpenCraft.cs` | Fired when crafting UI opens |
| `EventInventoryOnCloseMerchant` | `UI/CloseMerchant.cs` | Fired when merchant UI closes |
| `EventInventoryOnOpenMerchant` | `UI/OpenMerchant.cs` | Fired when merchant UI opens |
| `EventInventoryOnCloseTinker` | `UI/CloseTinker.cs` | Fired when tinker UI closes |
| `EventInventoryOnOpenTinker` | `UI/OpenTinker.cs` | Fired when tinker UI opens |

---

## 3. Instructions

Located in `VisualScripting/Instructions/`

### Inventory Instructions

| Instruction | File | Description |
|-------------|------|-------------|
| `InstructionInventoryAddItem` | `InstructionInventoryAddItem.cs` | Adds an item to a bag |
| `InstructionInventoryCraftItem` | `CraftItem.cs` | Crafts an item |
| `InstructionInventoryDropItem` | `DropItem.cs` | Drops an item into the world |
| `InstructionInventoryEquipItem` | `EquipItem.cs` | Equips an item |
| `InstructionInventoryFavoriteItem` | `FavoriteItem.cs` | Toggles favorite on an item |
| `InstructionInventoryOpenBag` | `OpenBag.cs` | Opens a bag UI |
| `InstructionInventoryOpenContainer` | `OpenContainer.cs` | Opens a container UI |
| `InstructionInventoryOpenCraft` | `OpenCraft.cs` | Opens the crafting UI |
| `InstructionInventoryOpenMerchant` | `OpenMerchant.cs` | Opens a merchant UI |
| `InstructionInventoryOpenTinker` | `OpenTinker.cs` | Opens the tinker UI |
| `InstructionInventoryRemoveItem` | `RemoveItem.cs` | Removes an item from a bag |
| `InstructionInventorySellItem` | `SellItem.cs` | Sells an item to a merchant |
| `InstructionInventorySetCurrency` | `SetCurrency.cs` | Sets currency amount on a bag |
| `InstructionInventorySmeltItem` | `SmeltItem.cs` | Smelts/dismantles an item |
| `InstructionInventorySocketItem` | `SocketItem.cs` | Attaches an item to a socket |
| `InstructionInventorySortBag` | `SortBag.cs` | Sorts a bag's contents |
| `InstructionInventoryUnequipItem` | `UnequipItem.cs` | Unequips an item |
| `InstructionInventoryUnsocketItem` | `UnsocketItem.cs` | Detaches an item from a socket |
| `InstructionInventoryUseItem` | `UseItem.cs` | Uses an item |

### UI Instructions

| Instruction | File | Description |
|-------------|------|-------------|
| `InstructionInventoryBagCloseUI` | `UI/InstructionInventoryBagCloseUI.cs` | Closes bag UI |
| `InstructionInventoryBagOpenUI` | `UI/BagOpenUI.cs` | Opens bag UI (via component) |
| `InstructionInventoryContainerCloseUI` | `UI/ContainerCloseUI.cs` | Closes container UI |
| `InstructionInventoryContainerOpenUI` | `UI/ContainerOpenUI.cs` | Opens container UI |
| `InstructionInventoryCraftCloseUI` | `UI/CraftCloseUI.cs` | Closes crafting UI |
| `InstructionInventoryCraftOpenUI` | `UI/CraftOpenUI.cs` | Opens crafting UI |
| `InstructionInventoryMerchantCloseUI` | `UI/MerchantCloseUI.cs` | Closes merchant UI |
| `InstructionInventoryMerchantOpenUI` | `UI/MerchantOpenUI.cs` | Opens merchant UI |
| `InstructionInventoryTinkerCloseUI` | `UI/TinkerCloseUI.cs` | Closes tinker UI |
| `InstructionInventoryTinkerOpenUI` | `UI/TinkerOpenUI.cs` | Opens tinker UI |

---

## 4. Event Flow Diagrams

### Item Lifecycle Events

```
Item created in bag
  └─ EventInventoryOnAddItem
       └─ (if equipped) → EventInventoryOnEquipItem
            └─ (if socketed) → EventInventoryOnSocketItem
                 └─ (if unequipped) → EventInventoryOnUnequipItem
                      └─ (if unsocketed) → EventInventoryOnUnsocketItem
                           └─ (if removed) → EventInventoryOnRemoveItem
                                └─ (if dropped) → EventInventoryOnDropItem
                                └─ (if sold) → EventInventoryOnSellItem
                                └─ (if crafted into) → removed as ingredient

Item used
  └─ EventInventoryOnUseItem
       └─ (if consumable) → removed

Item crafted
  └─ EventInventoryOnCraftItem

Item dismantled
  └─ EventInventoryOnSmeltItem
```

### UI Event Flow

```
Bag.OpenUI()
  └─ TBagUI.OnEnable → EventInventoryOnOpenBag

Merchant.OpenUI(clientBag)
  └─ MerchantUI.OnEnable → EventInventoryOnOpenMerchant

TinkerSkin.OpenUI(input, output)
  └─ TinkerUI.OnEnable → EventInventoryOnOpenTinker

Any UI close
  └─ OnDisable → EventInventoryOnClose{Type}
```
