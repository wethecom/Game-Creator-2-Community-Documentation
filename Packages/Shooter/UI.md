# UI Components — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  

---

## Table of Contents

1. [AmmoUI](#ammoui)
2. [CrosshairUI](#crosshairui)
3. [ReloadUI](#reloadui)
4. [ShooterWeaponUI](#shooterweaponui)

---

## AmmoUI

**Component Menu:** `Game Creator/UI/Shooter/Ammo UI`  
**Execution Order:** `EXECUTION_ORDER_LAST_LATER`

Displays ammunition information for a shooter weapon.

| Field | Type | Description |
|---|---|---|
| `Character` | `PropertyGetGameObject` | Source character (default: Player) |
| `Weapon` | `PropertyGetWeapon` | Weapon to display (default: Shooter Instance) |
| `InMagazine` | `TextReference` | Text showing rounds in magazine |
| `InPouch` | `TextReference` | Text showing rounds in reserve (total − in_magazine) |
| `InTotal` | `TextReference` | Text showing total ammo (shows "INFINITE" for infinite) |
| `MagazineFill` | `Image` | Fill image for magazine capacity ratio |
| `PrefabInMagazine` | `GameObject` | Prefab for individual round icons |
| `ContentInMagazine` | `RectTransform` | Container for round icon instances |
| `ActiveIfEmpty` | `GameObject` | Activated when magazine is empty |
| `ActiveIfFull` | `GameObject` | Activated when magazine is full |

**Update logic:** Reads `ShooterMunition.InMagazine` and `Magazine.GetTotalAmmo(args)` every frame. Computes `InPouch = Total - InMagazine`. If total ≥ `int.MaxValue`, displays "INFINITE".

---

## CrosshairUI

**Component Menu:** `Game Creator/UI/Shooter/Crosshair UI`  
**Execution Order:** `EXECUTION_ORDER_LAST_LATER`

Individual crosshair element controlled by accuracy.

| Field | Type | Description |
|---|---|---|
| `Reticle` | `RectTransform` | Reticle image positioned at aim point on screen |
| `Direction` | `enum (None/AwayFromPlayer/AwayFromScreenCenter)` | Reticle rotation mode |
| `AccuracyPosition` | `RectTransform` | Position animated by accuracy (X/Y range) |
| `AccuracySize` | `RectTransform` | Width/height animated by accuracy |
| `AccuracyRotation` | `RectTransform` | Z-rotation animated by accuracy |
| `AccuracyScale` | `RectTransform` | Scale X/Y animated by accuracy |
| `AccuracyFill` | `Image` | Fill amount animated by accuracy |
| `AccuracyAlpha` | `Graphic` | Alpha animated by accuracy |

**`Refresh(Vector3 point, float accuracy)`** is called by `WeaponData.OnUpdate()` each frame:
1. Positions the reticle at the world-space aim point projected to screen space
2. Applies accuracy value (0 = worst spread, 1 = best) to all animated fields via `Mathf.Lerp(min, max, accuracy)`

**Reticle direction modes:**
- `None` — no rotation
- `AwayFromPlayer` — rotates away from the player's screen position
- `AwayFromScreenCenter` — rotates away from screen center

---

## ReloadUI

**Component Menu:** `Game Creator/UI/Shooter/Reload UI`  
**Execution Order:** `EXECUTION_ORDER_LAST_LATER`

Displays reload progress and quick-reload indicators.

| Field | Type | Description |
|---|---|---|
| `Character` | `PropertyGetGameObject` | Source character (default: Player) |
| `Weapon` | `PropertyGetWeapon` | Weapon to monitor |
| `ActiveIfReloading` | `GameObject` | Active while reload is in progress |
| `ActiveInQuickReloadRange` | `GameObject` | Active when current time is within quick-reload window |
| `ActiveFailQuickReload` | `GameObject` | Active after a failed quick-reload attempt (`TriedQuickReload`) |
| `ReloadProgressFill` | `Image` | Fill image for reload progress |
| `ReloadProgressScaleX` | `RectTransform` | X-scale progress indicator |
| `ReloadProgressScaleY` | `RectTransform` | Y-scale progress indicator |
| `QuickReloadRange` | `RectTransform` | UI element positioned over the quick-reload time window |

**Quick reload range positioning:** Sets `anchorMin.x` and `anchorMax.x` to the reload ratio range where quick-reload is possible, so the range indicator scales proportionally.

---

## ShooterWeaponUI

**Component Menu:** `Game Creator/UI/Shooter/Shooter Weapon UI`  
**Execution Order:** `EXECUTION_ORDER_LAST_LATER`

Displays general weapon information.

| Field | Type | Description |
|---|---|---|
| `Character` | `PropertyGetGameObject` | Source character (default: Player) |
| `WeaponName` | `TextReference` | Weapon name from `ShooterWeapon.GetName()` |
| `WeaponDescription` | `TextReference` | Weapon description from `GetDescription()` |
| `WeaponIcon` | `Image` | Icon from `GetIcon()` |
| `WeaponColor` | `Image` | Color from `GetColor()` |
| `ActiveHasWeapon` | `GameObject` | Active when a shooter weapon is equipped |
| `ActiveHasNoWeapon` | `GameObject` | Active when no shooter weapon is equipped |

Reads the active weapon from `Character.Combat.GetActiveWeapon<ShooterWeapon>()` each frame.
