# Visual Scripting Integration — API Reference

**Namespace:** `GameCreator.Runtime.Shooter`  
**Assembly:** `GameCreator.Runtime.Shooter`  

---

## Table of Contents

1. [Conditions](#conditions)
2. [Events](#events)
3. [Instructions](#instructions)

---

## Conditions

| Class | Description |
|---|---|
| `ConditionShooterHasEquipped` | Checks if a character has a specific `ShooterWeapon` equipped |
| `ConditionShooterHasSightID` | Checks if the weapon's current sight matches a given `IdString` |
| `ConditionShooterIsJammed` | Checks if the weapon is jammed via `WeaponData.IsJammed` |
| `ConditionShooterIsPullingTrigger` | Checks if the trigger is currently being pulled via `WeaponData.IsPullingTrigger` |
| `ConditionShooterIsReloading` | Checks if the weapon is being reloaded via `Reloading.IsReloading` |
| `ConditionShooterIsSightID` | Checks if a specific sight ID is currently active on the weapon |

---

## Events

| Class | Description |
|---|---|
| `EventShooterEquipWeapon` | Fired when a `ShooterWeapon` is equipped. Listens to `Character.Combat.EventEquip` |
| `EventShooterHit` | Fired when a shot hits a target. Triggered via `Trigger.OnReceiveCommand` with command name `"hit"` |
| `EventShooterUnequipWeapon` | Fired when a `ShooterWeapon` is unequipped. Listens to `Character.Combat.EventUnequip` |
| `EventShooterWeaponJam` | Fired when a weapon jams. Listens to `Jamming.EventJam` |
| `EventShooterWeaponJamFix` | Fired when a jam is fixed. Listens to `Jamming.EventFix` |
| `EventShooterWindChange` | Fired when `WindManager.Instance.EventChange` is invoked |

---

## Instructions

### Weapon Actions

| Instruction | Description |
|---|---|
| `InstructionShooterEquipWeapon` | Equips a `ShooterWeapon` on a character |
| `InstructionShooterUnequipWeapon` | Unequips a `ShooterWeapon` from a character |
| `InstructionShooterSetDefaultSight` | Resets the weapon to its default sight |
| `InstructionShooterSetSightId` | Switches the weapon to a specific sight by `IdString` |
| `InstructionShooterSetMagazine` | Sets `ShooterMunition.InMagazine` to a value |
| `InstructionShooterSetMunition` | Sets `ShooterMunition.Total` to a value |

### Firing

| Instruction | Description |
|---|---|
| `InstructionShooterFirePull` | Calls `ShooterStance.PullTrigger()` |
| `InstructionShooterFireRelease` | Calls `ShooterStance.ReleaseTrigger()` |
| `InstructionShooterFireCancel` | Calls `ShooterStance.CancelTrigger()` |

### Reload

| Instruction | Description |
|---|---|
| `InstructionShooterReload` | Calls `ShooterStance.Reload()` |
| `InstructionShooterCancelReload` | Calls `ShooterStance.StopReload()` with `ForceStop` reason |

### Jam

| Instruction | Description |
|---|---|
| `InstructionShooterJam` | Calls `ShooterStance.Jam()` |
| `InstructionShooterFixJam` | Calls `ShooterStance.FixJam()` |

### Shell

| Instruction | Description |
|---|---|
| `InstructionShooterEjectShell` | Calls `ShooterStance.EjectShell()` |

### IK / Lean

| Instruction | Description |
|---|---|
| `InstructionShooterIKHumanShooterActive` | Sets the active state of the `RigShooterHuman` IK rig |
| `InstructionShooterLean` | Sets `RigShooterHuman.LeanAmount` and `LeanDecay` |

### Wind

| Instruction | Description |
|---|---|
| `InstructionShooterSetWind` | Sets `WindManager.Instance.Wind` (full vector) |
| `InstructionShooterSetWindDirection` | Sets `WindManager.Instance.Direction` (normalized) |
| `InstructionShooterSetWindMagnitude` | Sets `WindManager.Instance.Magnitude` (float) |
