# Visual Scripting Integrations

All Visual Scripting nodes are in namespace `GameCreator.Runtime.Melee`.

---

## 1. Events

### `EventMeleeEquipWeapon`
- **Category:** `Melee/On Equip Weapon`
- **Description:** Fires when the character equips any `MeleeWeapon`.
- **Base:** `TEventCharacter`
- **Requires:** Character reference

Connects to `character.Combat.EventEquip`, filters for `MeleeWeapon`.

### `EventMeleeUnequipWeapon`
- **Category:** `Melee/On Unequip Weapon`
- **Description:** Fires when the character unequips any `MeleeWeapon`.
- **Base:** `TEventCharacter`

Connects to `character.Combat.EventUnequip`, filters for `MeleeWeapon`.

### `EventMeleeHit`
- **Category:** `Melee/On Melee Hit`
- **Description:** Fires when this Trigger's GameObject is hit by a melee Skill.
- **RequiresCollider:** `true`
- **System:** Listens for `CommandArgs` with command name `"on-melee-hit"` (stored as `COMMAND_HIT`).

Fired from `AttackSkill.OnUpdatePhaseStrike()` via `Trigger.OnReceiveCommand()`.

### `EventMeleeOnInputCharge`
- **Category:** `Melee/On Input Charge`
- **Description:** Fires when the character queues a Charge input.
- **Parameter:** `Key` (MeleeKey) — the key to listen for.
- **Base:** `TEventCharacter`
- **Connects to:** `MeleeStance.EventInputCharge`

### `EventMeleeOnInputExecute`
- **Category:** `Melee/On Input Execute`
- **Description:** Fires when the character queues an Execute input.
- **Parameter:** `Key` (MeleeKey) — the key to listen for.
- **Base:** `TEventCharacter`
- **Connects to:** `MeleeStance.EventInputExecute`

---

## 2. Conditions

### `ConditionMeleeHasEquipped`
- **Category:** `Melee/Has Equipped Melee`
- **Parameters:** Character, Weapon (MeleeWeapon)
- **Returns:** `true` if `character.Combat.IsEquipped(weapon)`

### `ConditionMeleeInPhase`
- **Category:** `Melee/In Attack Phase`
- **Parameters:** Character, Phases (MeleePhaseMask — bitmask)
- **Returns:** `true` if `(int)stance.CurrentPhase & (int)phaseMask > 0`

### `ConditionMeleeIsBlocking`
- **Category:** `Melee/Is Blocking`
- **Parameters:** Character
- **Returns:** `character.Combat.Block.IsBlocking`

### `ConditionMeleeWasCanceled`
- **Category:** `Melee/Last Cancel Successful`
- **Parameters:** Character
- **Returns:** `stance.LastCancelSuccessful`

### `ConditionMeleeInputToTarget`
- **Category:** `Input/Push to Target`
- **Description:** `true` if the player's input direction is toward the combat target (within 90°).
- **Base:** `TConditionMeleeInput` (DirectionSign = +1)

### `ConditionMeleeInputAgainstTarget`
- **Category:** `Input/Pull from Target`
- **Description:** `true` if the player's input direction is away from the combat target.
- **Base:** `TConditionMeleeInput` (DirectionSign = -1)

### `TConditionMeleeInput` (abstract base)
```csharp
protected abstract float DirectionSign { get; } // +1 = toward, -1 = away

protected override bool Run(Args args) {
    // Gets camera, character, input direction, target
    // Projects onto XZ plane, compares angle between target direction and input
    return Vector2.Angle(charactersDirection * DirectionSign, inputDirection) <= 90f;
}
```

### `ConditionMeleeCompareTimeLastBlock`
- **Category:** `Melee/Time since Last Block`
- **Parameters:** Character, Time (decimal)
- **Returns:** `currentTime - character.Combat.LastBlockTime < time`

### `ConditionMeleeCompareTimeLastBreak`
- **Category:** `Melee/Time since Last Break`
- **Parameters:** Character, Time (decimal)
- **Returns:** `currentTime - character.Combat.LastBreakTime < time`

### `ConditionMeleeCompareTimeLastParry`
- **Category:** `Melee/Time since Last Parry`
- **Parameters:** Character, Time (decimal)
- **Returns:** `currentTime - character.Combat.LastParryTime < time`

---

## 3. Instructions

### Equip Group (`Melee/Equip/`)

#### `InstructionMeleeEquipWeapon`
- **Title:** Equip Melee Weapon
- **Parameters:** Character, Weapon, Model (optional)
- **Action:** `await character.Combat.Equip(weapon, model, args)`

#### `InstructionMeleeUnequipWeapon`
- **Title:** Unequip Melee Weapon
- **Parameters:** Character, Weapon
- **Action:** `await character.Combat.Unequip(weapon, args)`

### Input Group (`Melee/Input/`)

#### `InstructionMeleeInputCharge`
- **Title:** Input Charge
- **Parameters:** Character, Key (MeleeKey)
- **Action:** `stance.InputCharge(key)`

#### `InstructionMeleeInputExecute`
- **Title:** Input Execute
- **Parameters:** Character, Key (MeleeKey)
- **Action:** `stance.InputExecute(key)`

#### `InstructionMeleeInputSetBuffer`
- **Title:** Set Buffer Window
- **Parameters:** Character, Buffer Window (decimal, seconds)
- **Action:** `stance.BufferWindow = value`

### Defense Group (`Melee/Defense/`)

#### `InstructionMeleeStartBlocking`
- **Title:** Start Blocking
- **Parameters:** Character
- **Action:** `character.Combat.Block.RaiseGuard()`

#### `InstructionMeleeStopBlocking`
- **Title:** Stop Blocking
- **Parameters:** Character
- **Action:** `character.Combat.Block.LowerGuard()`

#### `InstructionMeleeSetShield`
- **Title:** Set Shield
- **Parameters:** To (PropertySetShield), Shield (PropertyGetShield)
- **Action:** Stores shield reference to a variable

#### `InstructionMeleeSetDefense`
- **Title:** Set Defense
- **Parameters:** Character, Value (decimal)
- **Action:** `character.Combat.CurrentDefense = value`

### Skills Group (`Melee/Skills/`)

#### `InstructionMeleeSkill`
- **Title:** Play Melee Skill
- **Parameters:** Character, Target (optional), Weapon, Skill
- **Action:** `stance.PlaySkill(weapon, skill, target)`

#### `InstructionMeleeSetSkill`
- **Title:** Set Skill
- **Parameters:** To (PropertySetSkill), Skill (PropertyGetSkill)
- **Action:** Stores skill reference to a variable

#### `InstructionMeleeTryCancel`
- **Title:** Try Cancel Skill
- **Parameters:** Character
- **Action:** `stance.TryToCancel()`

#### `InstructionMeleeWaitSkill`
- **Title:** Wait until Phase
- **Parameters:** Character, Phase (FinishStrike / FinishRecovery)
- **Action:** Async wait until the skill phase reaches the chosen milestone

**Phase evaluation:**
| Phase | None/Reaction/Charge | Anticipation | Strike | Recovery |
|-------|---------------------|--------------|--------|----------|
| FinishStrike | ✅ | ❌ | ❌ | ✅ |
| FinishRecovery | ✅ | ❌ | ❌ | ❌ |

#### `InstructionMeleeResetBlockTime`
- **Title:** Reset Block Time
- **Parameters:** Character
- **Action:** `character.Combat.ResetBlockTime()`

#### `InstructionMeleeResetParryTime`
- **Title:** Reset Parry Time
- **Parameters:** Character
- **Action:** `character.Combat.ResetParryTime()`

#### `InstructionMeleeResetBreakTime`
- **Title:** Reset Break Time
- **Parameters:** Character
- **Action:** `character.Combat.ResetBreakTime()`

#### `InstructionMeleeResetHitsBuffer`
- **Title:** Reset Skill Hits
- **Parameters:** Character
- **Action:** `stance.ResetHitsBuffer()`

#### `InstructionMeleeReact`
- **Title:** Play Melee Reaction
- **Category:** `Melee/Skills/Play Melee Reaction`
- **Parameters:** Character, Attacker, Reaction (MeleeReaction), Direction, Force
- **Action:** `stance.PlayReaction(attacker, input, reaction, fallback: true)`
