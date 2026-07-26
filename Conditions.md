# Conditions — How They Work

**Namespace:** `GameCreator.Runtime.VisualScripting`

Conditions are predicates — they check whether something is true or false. They live inside **Branches**, which pair a condition check with an instruction list to execute when that condition passes.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Condition (abstract)                             │
│  Extends TPolymorphicItem<Condition>                                 │
│                                                                      │
│  +Check(Args) → bool       (applies sign inversion)                  │
│  +Run(Args) → bool         (abstract — your logic)                   │
│  -Sign                     (true/false toggle, default = true)       │
└─────────────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          Branch                                       │
│  Serializable: Condition[] + InstructionList                          │
│                                                                      │
│  Evaluate(Args) → BranchResult                                       │
│    └─ runs all conditions, if all true → execute InstructionList     │
│    └─ returns: True, False, or RunInstructions                       │
└─────────────────────────────────────────────────────────────────────┘
                          │ 1..*
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        BranchList                                     │
│  TPolymorphicList<Branch>                                             │
│                                                                      │
│  Evaluate(Args) → bool                                               │
│    └─ iterates branches in order, runs first matching branch         │
│    └─ CheckMode: AND (all conditions must pass) or OR (any one)      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Condition

**File:** `Conditions/Condition.cs`

### What It Is

Abstract base for all condition checks. Each condition evaluates a single predicate.

### Properties

| Property | Description |
|---|---|
| `Title` | Returns `"If {Summary}"` or `"Not {Summary}"` depending on the `Sign` |
| `Summary` | (abstract) Short description shown in the Inspector |

### Sign Inversion

The `Sign` field (a toggle in the Inspector) allows inverting any condition:

| Sign | Check() behavior |
|---|---|
| `true` (default) | Returns `Run(args)` as-is |
| `false` | Returns `!Run(args)` |

This means every condition doubles as a "NOT" version without writing a separate class.

### How Check() Works

```csharp
public bool Check(Args args)
{
    return this.Sign ? this.Run(args) : !this.Run(args);
}
```

### How to Write a Custom Condition

#### Template: Minimal

```csharp
using GameCreator.Runtime.Common;
using GameCreator.Runtime.VisualScripting;
using UnityEngine;

[Title("Is Object Active")]
[Category("GameObjects/Active")]
[Description("Returns true if the GameObject is active in the scene")]
[Image(typeof(IconCubeSolid), ColorTheme.Type.Green)]

public class ConditionIsActive : Condition
{
    [SerializeField] private PropertyGetGameObject m_Target = new PropertyGetGameObject();

    protected override string Summary => $"{this.m_Target} is active";

    protected override bool Run(Args args)
    {
        GameObject target = this.m_Target.Get(args);
        return target != null && target.activeInHierarchy;
    }
}
```

#### Template: With Parameterised Comparison

```csharp
using GameCreator.Runtime.Common;
using GameCreator.Runtime.VisualScripting;
using UnityEngine;

[Title("Health Above")]
[Category("Stats/Health")]
[Description("Returns true if the target's health exceeds a threshold")]
[Keywords("HP", "Life", "Compare")]

public class ConditionHealthAbove : Condition
{
    [SerializeField] private PropertyGetGameObject m_Target   = new PropertyGetGameObject();
    [SerializeField] private PropertyGetDecimal   m_Threshold = new PropertyGetDecimal(50f);

    protected override string Summary =>
        $"{this.m_Target} health > {this.m_Threshold}";

    protected override bool Run(Args args)
    {
        GameObject target = this.m_Target.Get(args);
        if (target == null) return false;

        // Example: read a Stats trait via the Traits component
        Traits traits = target.Get<Traits>();
        if (traits == null) return false;

        float health = (float)traits.RuntimeStats
            .Get(StatIDHealth)?.Value;

        float threshold = (float)this.m_Threshold.Get(args);
        return health > threshold;
    }
}
```

#### Template: Compound (checking multiple things)

```csharp
[Title("In Range And Has Line Of Sight")]
[Category("AI/Combat")]
[Description("Returns true if the target is within attack range and there is no obstruction")]

public class ConditionInRangeAndLoS : Condition
{
    [SerializeField] private PropertyGetGameObject m_Self   = new PropertyGetGameObject();
    [SerializeField] private PropertyGetGameObject m_Target = new PropertyGetGameObject();
    [SerializeField] private PropertyGetDecimal    m_Range  = new PropertyGetDecimal(10f);

    protected override string Summary =>
        $"{m_Self} in range & LoS to {m_Target}";

    protected override bool Run(Args args)
    {
        GameObject self   = this.m_Self.Get(args);
        GameObject target = this.m_Target.Get(args);
        if (self == null || target == null) return false;

        float range = (float)this.m_Range.Get(args);
        float dist  = Vector3.Distance(self.transform.position, target.transform.position);
        if (dist > range) return false;

        // Line-of-sight check
        Vector3 dir = (target.transform.position - self.transform.position).normalized;
        return !Physics.Raycast(
            self.transform.position + Vector3.up,
            dir, dist, LayerMask.GetMask("Environment")
        );
    }
}
```

#### Calling Conditions From Code

```csharp
// Manual evaluation of a single condition
ConditionIsActive condition = new ConditionIsActive
{
    m_Target = new PropertyGetGameObject(myObject)
};
bool result = condition.Check(new Args(gameObject));

// Evaluating a BranchList programmatically
BranchList branches = new BranchList(
    new Branch(
        new ConditionList(
            new ConditionIsActive { m_Target = new PropertyGetGameObject(door) }
        ),
        new InstructionList(
            new InstructionCommonDebugComment { Comment = "Door is active!" }
        )
    ),
    new Branch(
        new ConditionList(
            new ConditionIsActive
            {
                m_Target = new PropertyGetGameObject(door),
                Sign = false   // ← Sign inverted: "is NOT active"
            }
        ),
        new InstructionList(
            new InstructionCommonDebugComment { Comment = "Door is inactive!" }
        )
    )
);

bool passed = branches.Evaluate(new Args(gameObject));
Debug.Log(passed ? "A branch matched" : "No branch matched");
```

#### Working With `Sign` Inversion

The `Sign` field is a boolean you expose as a toggle in the Inspector. It wraps `Run()`:

```csharp
public bool Check(Args args) => Sign ? Run(args) : !Run(args);
```

To support this in the Inspector, the `[ConditionToggle]` attribute marks which property is the sign:

```csharp
[ConditionToggle]
[SerializeField] private bool m_Sign;
```

When `m_Sign` is toggled off, the Inspector shows the title prefixed with "Not" and the Summary is inverted.

---

## ConditionList

**File:** `Conditions/ConditionList.cs`

A `TPolymorphicList<Condition>` — a serializable list of conditions. Used inside `Branch` to group multiple checks.

---

## Branch

**File:** `Conditions/Branch.cs`

### What It Is

A serializable pair: a `ConditionList` (what to check) + an `InstructionList` (what to do if conditions pass).

### Evaluate Flow

```
Branch.Evaluate(Args) → BranchResult:
  1. If no conditions → check each condition with AND/OR mode
  2. If all required conditions pass → execute InstructionList
  3. Return True (passed), False (failed), or RunInstructions (passed + executed)
```

### BranchResult

**File:** `Conditions/Helpers/BranchResult.cs`

| Value | Meaning |
|---|---|
| `False` | Conditions did not pass |
| `True` | Conditions passed (no instructions to run) |
| `RunInstructions` | Conditions passed and instructions were executed |

---

## BranchList

**File:** `Conditions/BranchList.cs`

### What It Is

A `TPolymorphicList<Branch>` — an ordered list of branches. Provides the main evaluation logic used by `Trigger` and `Conditions` components.

### CheckMode

**File:** `Conditions/Enums/CheckMode.cs`

| Mode | Behavior |
|---|---|
| `AND` | **All** conditions in a branch must pass (default) |
| `OR` | **Any** condition in a branch passing is sufficient |

### Evaluate Flow

```
BranchList.Evaluate(Args) → bool:
  └─ for each Branch in order:
       └─ Branch.Evaluate(args)
            ├─ if False → continue to next Branch
            ├─ if True or RunInstructions → return true immediately
  └─ if no branch passed → return false
```

This is a **first-match-wins** evaluation — the first branch whose conditions pass gets its instructions executed and the rest are skipped.

---

## Condition Host Components

Three components use this system:

### Trigger

**File:** `Components/Trigger.cs`

Contains an optional `BranchList`. If set, it is evaluated before the main `InstructionList`:

```
Event fires → Trigger.Execute(args)
  ├─ if BranchList exists:
  │    └─ BranchList.Evaluate(args) → first matching branch runs
  │    └─ if none match → nothing happens
  └─ else:
       └─ main InstructionList runs
```

### Conditions

**File:** `Components/Conditions.cs`

A standalone `BranchList` host. No event, no instructions — purely evaluates conditions and fires the matching branch's instruction list.

```csharp
Conditions.Invoke(GameObject self) → BranchList.Evaluate(args)
```

### Actions

**File:** `Components/Actions.cs`

A standalone `InstructionList` host. No events, no conditions. Manual invocation only.

---

## Built-in Condition Catalog

### Audio — `Conditions/Collection/Audio/`
`ConditionAudioIsPlayAmbient` · `IsPlayMusic` · `IsPlaySoundEffect` · `IsPlaySpeech` · `IsPlaySpeechTarget` · `IsPlayUI`

### Cameras — `Conditions/Collection/Cameras/`
`ConditionCameraShotActive`

### Characters — `Conditions/Collection/Characters/`

**Animation:** `ConditionCharacterIsHumanoid` · `ConditionCharacterStateLayer`

**Busy:** `ConditionCharacterBusyArms` · `BusyLeftArm` · `BusyLeftLeg` · `BusyLegs` · `BusyRightArm` · `BusyRightLeg` · `IsAvailable` · `IsBusy`

**Combat:** `ConditionCharacterIsInvincible`

**Interaction:** `ConditionCharacterCanInteract`

**Navigation:** `IsAirborne` · `IsDashing` · `IsGrounded` · `IsIdle` · `IsMoving` · `RaycastFloor`

**Properties:** `CanJump` · `CompareGravity` · `CompareHeight` · `CompareJumpForce` · `CompareMass` · `CompareRadius` · `CompareSpeed` · `CompareTerminalVelocity` · `IsControllable` · `IsDead` · `IsPlayer` · `Phase`

**Visuals:** `HasPropAttached`

### GameObjects — `Conditions/Collection/GameObjects/`
`ConditionGameObjectActive` · `Compare` · `ComponentEnabled` · `ComponentExists` · `Exists` · `LayerMask` · `Tag`

### Input — `Conditions/Collection/Input/`
`ConditionInputGamepadHeldDown` · `GamepadRelease` · `IsGamepadPress` · `IsInputAssetPress` · `IsInputHeldDown` · `IsInputRelease` · `IsKeyPress` · `KeyHeldDown` · `KeyRelease` · `MouseHeldDown` · `MousePress` · `MouseRelease`

### Math — `Conditions/Collection/Math/`

**Arithmetic:** `ConditionMathCompareDecimals` · `CompareIntegers`

**Boolean:** `AlwaysFalse` · `AlwaysTrue` · `CompareBooleans`

**Geometry:** `CompareDirections` · `CompareDistance` · `CompareFlatDistance` · `ComparePoints` · `CompareVerticalDistance`

### Physics — `Conditions/Collection/Physics/`
`ConditionPhysicsCharacter3DFits` · `CheckBox2D` · `CheckBox3D` · `CheckCapsule` · `CheckCircle` · `CheckSphere` · `IsKinematic` · `IsSleeping` · `Raycast2D` · `Raycast3D`

### Platforms — `Conditions/Collection/Platforms/`
`CheckPlatform` · `IsBatch` · `IsConsole` · `IsEditor` · `IsMobile`

### Scenes — `Conditions/Collection/Scenes/`
`ConditionScenesIsLoaded`

### Storage — `Conditions/Collection/Storage/`
`HasSave` · `HasSaveAtSlot`

### Text — `Conditions/Collection/Text/`
`ConditionTextContains` · `Equals`

### Transforms — `Conditions/Collection/Transforms/`
`ConditionTransformChildCount` · `IsChild` · `Siblings`

### Variables — `Conditions/Collection/Variables/`
`ConditionVariablesListEmpty`

### VisualScripting — `Conditions/Collection/VisualScripting/`
`ConditionVisualScriptingConditionsAND` · `ConditionsOR`
