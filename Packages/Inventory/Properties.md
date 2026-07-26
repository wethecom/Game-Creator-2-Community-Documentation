# GameCreator Inventory — Property Getter/Setter Types

**Namespace:** `GameCreator.Runtime.Inventory`  
**Source Root:** `Packages/Inventory/Runtime/Classes/Properties/`

These are polymorphic property fields used in the Visual Scripting system to get/set values related to inventory objects.

---

## 1. Get Property Fields

### Item Getters

Located in `Classes/Properties/Fields/Get/`

| Class | File | Description |
|-------|------|-------------|
| `PropertyGetItem` | `PropertyGetItem.cs` | Polymorphic getter for `Item` references |

**Type implementations** (`Classes/Properties/Types/Get/Item/`):

| Type | Description |
|------|-------------|
| `GetItemGlobalList` | Gets item from a global list variable |
| `GetItemGlobalName` | Gets item by global variable name |
| `GetItemLastAdded` | Gets the last item added to a bag |
| `GetItemLastDropped` | Gets the last item dropped |
| `GetItemLastEquipped` | Gets the last item equipped |
| `GetItemLastPickup` | Gets the last item picked up |
| `GetItemLastRemoved` | Gets the last item removed |
| `GetItemLastSold` | Gets the last item sold |
| `GetItemLocalList` | Gets item from a local list variable |
| `GetItemLocalName` | Gets item by local variable name |

### LootTable Getters

**File:** `Classes/Properties/Fields/Get/PropertyGetLootTable.cs`

| Type | Description |
|------|-------------|
| `GetLootTableGlobalList` | Gets loot table from global list |
| `GetLootTableGlobalName` | Gets loot table by global name |
| `GetLootTableLocalList` | Gets loot table from local list |
| `GetLootTableLocalName` | Gets loot table by local name |

### RuntimeItem Getters

**File:** `Classes/Properties/Fields/Get/PropertyGetRuntimeItem.cs`

| Type | Description |
|------|-------------|
| `GetRuntimeItemGlobalList` | From global list |
| `GetRuntimeItemGlobalName` | By global name |
| `GetRuntimeItemLocalList` | From local list |
| `GetRuntimeItemLocalName` | By local name |
| `GetRuntimeItemLastAdded` | Last added to bag |
| `GetRuntimeItemLastDropped` | Last dropped |
| `GetRuntimeItemLastEquipped` | Last equipped |
| `GetRuntimeItemLastPickup` | Last picked up |
| `GetRuntimeItemLastRemoved` | Last removed |
| `GetRuntimeItemLastSold` | Last sold |

### Decimal (Numeric) Getters

Located in `Classes/Properties/Types/Get/Decimal/`

| Type | File | Description |
|------|------|-------------|
| `GetDecimalBagInventoryHeight` | `GetDecimalBagInventoryHeight.cs` | Bag shape height |
| `GetDecimalBagInventoryWidth` | `GetDecimalBagInventoryWidth.cs` | Bag shape width |
| `GetDecimalInventoryWeight` | `GetDecimalInventoryWeight.cs` | Current bag weight |
| `GetDecimalInventoryWeightMax` | `GetDecimalInventoryWeightMax.cs` | Max bag weight |
| `GetDecimalItemPropertyValue` | `GetDecimalItemPropertyValue.cs` | A numeric property value from an Item |
| `GetDecimalItemStackCount` | `GetDecimalItemStackCount.cs` | Stack count of an item |
| `GetDecimalItemStackMax` | `GetDecimalItemStackMax.cs` | Max stack of an item |
| `GetDecimalRuntimeItemCooldown` | `GetDecimalRuntimeItemCooldown.cs` | Total cooldown duration |
| `GetDecimalRuntimeItemCooldownRemaining` | `GetDecimalRuntimeItemCooldownRemaining.cs` | Remaining cooldown time |
| `GetDecimalRuntimeItemPropertyValue` | `GetDecimalRuntimeItemPropertyValue.cs` | A numeric property value from a RuntimeItem |

### Color Getters

| Type | File | Description |
|------|------|-------------|
| `GetColorItemPropertyColor` | `GetColorItemPropertyColor.cs` | Color from an Item property |
| `GetColorItemPropertySelected` | `GetColorItemPropertySelected.cs` | Color from the selected item's property |

### Sprite Getters

| Type | File | Description |
|------|------|-------------|
| `GetSpriteItemProperty` | `GetSpriteItemProperty.cs` | Sprite from an Item property |
| `GetSpriteItemPropertySelected` | `GetSpriteItemPropertySelected.cs` | Sprite from selected item property |

### String Getters

| Type | File | Description |
|------|------|-------------|
| `GetStringBagName` | `GetStringBagName.cs` | Name of the bag |
| `GetStringItemProperty` | `GetStringItemProperty.cs` | Text property from an Item |
| `GetStringItemPropertySelected` | `GetStringItemPropertySelected.cs` | Text property from selected item |

### GameObject Getters

| Type | File | Description |
|------|------|-------------|
| `GetGameObjectBag` | `GetGameObjectBag.cs` | Gets the Bag GameObject |
| `GetGameObjectItemPrefab` | `GetGameObjectItemPrefab.cs` | Gets the item's world prefab |

---

## 2. Set Property Fields

### Item Setters

**File:** `Classes/Properties/Fields/Set/PropertySetItem.cs`

| Type | Description |
|------|-------------|
| `SetItemGlobalList` | Sets item in a global list |
| `SetItemGlobalName` | Sets item by global name |
| `SetItemLocalList` | Sets item in a local list |
| `SetItemLocalName` | Sets item by local name |

### LootTable Setters

**File:** `Classes/Properties/Fields/Set/PropertySetLootTable.cs`

| Type | Description |
|------|-------------|
| `SetLootTableGlobalList` | Sets in global list |
| `SetLootTableGlobalName` | Sets by global name |
| `SetLootTableLocalList` | Sets in local list |
| `SetLootTableLocalName` | Sets by local name |

### RuntimeItem Setters

**File:** `Classes/Properties/Fields/Set/PropertySetRuntimeItem.cs`

| Type | Description |
|------|-------------|
| `SetRuntimeItemGlobalList` | Sets in global list |
| `SetRuntimeItemGlobalName` | Sets by global name |
| `SetRuntimeItemLocalList` | Sets in local list |
| `SetRuntimeItemLocalName` | Sets by local name |

### Number Setters

Located in `Classes/Properties/Types/Set/Number/`

| Type | File | Description |
|------|------|-------------|
| `SetNumberBagCooldown` | `SetNumberBagCooldown.cs` | Sets cooldown duration for an item on a bag |
| `SetNumberRuntimeItemProperty` | `SetNumberRuntimeItemProperty.cs` | Sets a numeric property on a RuntimeItem |
| `SetNumberRuntimeItemStack` | `SetNumberRuntimeItemStack.cs` | Sets the stack count of a RuntimeItem |

### String Setters

| Type | File | Description |
|------|------|-------------|
| `SetStringRuntimeItemProperty` | `SetStringRuntimeItemProperty.cs` | Sets a text property on a RuntimeItem |
