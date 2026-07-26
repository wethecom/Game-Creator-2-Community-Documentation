# Property Getter/Setter Types — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  

---

## Table of Contents

1. [Get Property Types](#get-property-types)
2. [Set Property Types](#set-property-types)

---

## Get Property Types

### Get — Decimals

| Class | Description |
|---|---|
| `GetDecimalChargeRatio` | Returns the charge ratio (0–1) of the most recent shot from `ShotData.LastChargeRatio` |
| `GetDecimalInMagazine` | Returns current rounds in magazine from `ShooterMunition.InMagazine` |
| `GetDecimalInPouch` | Returns ammo in pouch (total − in_magazine) |
| `GetDecimalLastShotCharge` | Alias for charge ratio of last shot |
| `GetDecimalLastShotDistance` | Returns `ShotData.LastDistance` |
| `GetDecimalLastShotPierces` | Returns `ShotData.LastNumPierces` |
| `GetDecimalMunition` | Returns total ammo from `Magazine.GetTotalAmmo(args)` |
| `GetDecimalWind` | Returns `WindManager.Instance.Magnitude` |

### Get — Direction

| Class | Description |
|---|---|
| `GetDirectionShooterLastShotDirection` | Returns the normalized shoot direction from the last shot (`ShotData.LastShooterDirection`) |
| `GetDirectionWindDirection` | Returns `WindManager.Instance.Direction` |
| `GetDirectionWindForce` | Returns `WindManager.Instance.Wind` (direction × magnitude) |

### Get — GameObject

| Class | Description |
|---|---|
| `GetGameObjectReloadingCurrentMagazine` | Returns the current magazine object from the reloading stance |
| `GetGameObjectPreviousMagazine` | Returns the previous magazine object from the reloading stance |
| `GetGameObjectShooterLastGameObjectHit` | Returns `ShotData.LastHitObject` |
| `GetGameObjectShooterLastPropShot` | Returns `ShotData.LastProp` |

### Get — Position

| Class | Description |
|---|---|
| `GetPositionShooterLastHitPosition` | Returns `ShotData.LastHitPosition` |
| `GetPositionLastShooterPosition` | Returns `ShotData.LastShooterPosition` |

### Get — Weapon

| Class | Description |
|---|---|
| `GetWeaponShooterGlobalList` | Gets a `ShooterWeapon` from a Global List variable by ID |
| `GetWeaponShooterGlobalName` | Gets a `ShooterWeapon` from a Global Name variable by ID |
| `GetWeaponShooterLocalList` | Gets a `ShooterWeapon` from a Local List variable by ID |
| `GetWeaponShooterLocalName` | Gets a `ShooterWeapon` from a Local Name variable by ID |
| `GetWeaponShooterCharacter` | Gets the active `ShooterWeapon` from a Character's combat |
| `GetWeaponShooterInstance` | Returns a direct `ShooterWeapon` asset reference |
| `GetWeaponShooterLastShot` | Returns `ShotData.LastShooterWeapon` |

---

## Set Property Types

### Set — Numbers

| Class | Description |
|---|---|
| `SetNumberInMagazine` | Sets `ShooterMunition.InMagazine` on the character's munition for the weapon |
| `SetNumberMunition` | Sets `ShooterMunition.Total` on the character's munition for the weapon |

### Set — Weapon

| Class | Description |
|---|---|
| `SetWeaponShooterGlobalList` | Sets a `ShooterWeapon` reference in a Global List variable |
| `SetWeaponShooterGlobalName` | Sets a `ShooterWeapon` reference in a Global Name variable |
| `SetWeaponShooterLocalList` | Sets a `ShooterWeapon` reference in a Local List variable |
| `SetWeaponShooterLocalName` | Sets a `ShooterWeapon` reference in a Local Name variable |
