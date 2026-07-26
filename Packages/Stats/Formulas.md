# Formula System & Math Expression Engine

**Namespace:** `GameCreator.Runtime.Stats`

## Overview

Formulas are string-based math expressions that dynamically compute stat values from other stats, attributes, and variables. They use a custom expression evaluator based on the **Shunting-Yard algorithm** with **Reverse Polish Notation (RPN)**.

```
Formula ScriptableObject
  ├─ m_Formula (string — the expression)
  ├─ m_Table (Table — for table functions)
  │
  └─ Runtime (cached after first parse):
       ├─ m_Expression (Expression)
       ├─ m_Domain (Domain)
       └─ m_Parameters (Parameter[])

Evaluate(source, target) → double
```

---

## Formula ScriptableObject

**File:** `ScriptableObjects/Formula.cs`

| Property | Type | Description |
|----------|------|-------------|
| `Exists` | `bool` | True if the formula string is non-empty |
| `LastFormulaResult` | `double` | Static — the result of the last formula evaluation (for debugging) |

**Method:** `Calculate(GameObject source, GameObject target)`

### Parameter Syntax

Formulas reference external values through a clause syntax. These are replaced with `#` placeholders during initialization:

| Syntax | Source | Resolves To |
|--------|--------|-------------|
| `source.base[name]` | Source's Traits | Stat base value |
| `source.stat[name]` | Source's Traits | Stat computed value |
| `source.attr[name]` | Source's Traits | Attribute current value |
| `target.base[name]` | Target's Traits | Stat base value |
| `target.stat[name]` | Target's Traits | Stat computed value |
| `target.attr[name]` | Target's Traits | Attribute current value |
| `source.var[name]` | Source's LocalNameVariables | Variable value |
| `target.var[name]` | Target's LocalNameVariables | Variable value |

**Example formula:**
```
source.stat[strength] * 2 + target.attr[armor] + table.level(experience)
```

### Initialization Flow

```
Initialize()
  ├─ FindParameter() — regex matches clause patterns, finds leftmost
  ├─ Replace clause with '#' placeholder
  ├─ Store Parameter(name, InputHandle delegate)
  ├─ new Expression(modified formula)
  └─ new Domain()

Calculate(source, target)
  ├─ domain.Set(table, source, target)
  ├─ SetInputs() — invoke each Parameter's InputHandle to resolve doubles
  └─ expression.Evaluate(domain, inputs, out result)
```

---

## Expression Engine

**File:** `Math/Expression.cs`

The expression engine parses a formula string into RPN tokens and evaluates them.

### Pipeline

```
Input String
    │
    ▼
CleanInput() ──► lowercase, trim, remove trailing operators
    │
    ▼
InputToTokens() ──► split into tokens on operators/brackets/spaces
    │
    ▼
SetupVariables() ──► replace '#' placeholders with '#0', '#1', etc.
    │
    ▼
FixUnaryOperators() ──► convert unary '-' to '_' (negation)
    │
    ▼
FormatToRPN() ──► Shunting-Yard Algorithm → RPN queue
    │
    ▼
EvaluateTokens() ──► process RPN → stack evaluation → result
```

### Shunting-Yard Algorithm

The `FormatToRPN` method converts infix tokens to Reverse Polish Notation:

```
For each token:
  If operator: pop operators with higher/equal precedence (L-assoc) or higher (R-assoc)
  If '(': push to operator stack
  If ')': pop to output until '('
  If ',': pop to output until '('
  Else (number/variable): output directly

After loop: pop remaining operators to output
```

### Operators & Functions

| Token | Function | Precedence | Inputs | Assoc | Description |
|-------|----------|------------|--------|-------|-------------|
| `+` | Add | 2 | 2 | L | Addition |
| `-` | Sub | 2 | 2 | L | Subtraction |
| `*` | Mul | 3 | 2 | L | Multiplication |
| `/` | Div | 3 | 2 | L | Division |
| `%` | Mod | 3 | 2 | L | Modulo |
| `^` | Pow | 5 | 2 | R | Exponentiation |
| `_` | Neg | 5 | 1 | L | Unary negation |
| `sqrt` | Sqrt | 4 | 1 | L | Square root |
| `cos` | Cos | 4 | 1 | L | Cosine |
| `sin` | Sin | 4 | 1 | L | Sine |
| `tan` | Tan | 4 | 1 | L | Tangent |
| `floor` | Floor | 4 | 1 | L | Floor |
| `ceil` | Ceil | 4 | 1 | L | Ceiling |
| `round` | Round | 4 | 1 | L | Round |
| `min` | Min | 4 | 2 | L | Minimum |
| `max` | Max | 4 | 2 | L | Maximum |
| `random` | Random | 4 | 2 | L | Random range `[a,b)` |
| `dice` | Dice | 4 | 2 | L | Dice roll: `rolls`d`sides` |
| `chance` | Chance | 4 | 1 | L | Percentage check (0/1) |
| `table.level` | Table_Level | 4 | 1 | L | Level from cumulative XP |
| `table.value` | Table_Value | 4 | 1 | L | Cumulative XP for level |
| `table.increment` | Table_Increment | 4 | 1 | L | XP for a level step |
| `table.current` | Table_Current | 4 | 1 | L | XP earned at current level |
| `table.next` | Table_Next | 4 | 1 | L | XP to next level |
| `table.ratio` | Table_Ratio | 4 | 1 | L | Progress ratio at current level |

### Evaluation

The `EvaluateTokens` method processes RPN tokens:

```
For each token:
  If operator:
    Pop N values (N = operator.Inputs)
    EvaluateOp(domain, values, function)
    Push result
  Else (number/variable):
    Push token

Final single value on stack = result
```

### Constants

- `pi` — Mathematical π

### Example Evaluation

```
Formula: "source.stat[strength] * 2 + 5"

After tokenization and substitution:
  #0 * 2 + 5

In RPN:
  #0 2 * 5 +

Evaluation:
  Push #0 (resolved to 10)
  Push 2
  Pop 2, Pop #0 → 10 * 2 = 20, Push 20
  Push 5
  Pop 5, Pop 20 → 20 + 5 = 25, Push 25
  Result: 25
```

---

## Domain

**File:** `Math/Classes/Domain.cs`

Stores the evaluation context for a formula execution.

| Property | Type | Description |
|----------|------|-------------|
| `Table` | `Table` | The table asset for table.* functions |
| `Source` | `GameObject` | Source game object (for source.* parameters) |
| `Target` | `GameObject` | Target game object (for target.* parameters) |

Method `Set(Table, GameObject, GameObject)` assigns all three.

---

## Input

**File:** `Math/Classes/Input.cs`

```csharp
internal delegate double InputHandle(Domain domain, string name);
```

Maps a regex pattern to a resolver function. The Formula's static `Inputs` array defines 8 patterns (source.base, source.stat, source.attr, target.base, target.stat, target.attr, source.var, target.var).

---

## Parameter

**File:** `Math/Classes/Parameter.cs`

```csharp
internal class Parameter
{
    string Name { get; }       // Extracted clause name (e.g., "strength")
    InputHandle Function { get; } // Resolver delegate
}
```

---

## Operator

**File:** `Math/Classes/Operator.cs`

```csharp
internal class Operator
{
    Function Type;          // The operation to perform
    int Precedence;         // Operator precedence (higher = evaluated first)
    Associativity Associativity;  // L (Left) or R (Right)
    int Inputs;             // Number of operands (1 for unary, 2 for binary)
}
```

---

## Associativity

**File:** `Math/Enums/Associativity.cs`

```csharp
internal enum Associativity { L, R }
```

---

## Function

**File:** `Math/Enums/Function.cs`

All 25 supported operations: `Add`, `Sub`, `Mul`, `Div`, `Mod`, `Neg`, `Pow`, `Sqrt`, `Sin`, `Cos`, `Tan`, `Floor`, `Ceil`, `Round`, `Min`, `Max`, `Random`, `Dice`, `Chance`, `Table_Level`, `Table_Value`, `Table_Increment`, `Table_Current`, `Table_Next`, `Table_Ratio`.

---

## RandomPCG

**File:** `Math/Structs/RandomPCG.cs`

Permuted Congruential Generator (PCG) for deterministic random operations.

| Method | Description |
|--------|-------------|
| `Range(double a, double b)` | Random value in `[a, b)` |
| `Dice(double rolls, double sides)` | Sum of N rolls of a M-sided die |
| `Chance(double chance)` | Returns 1.0 if random < chance, else 0.0 |

Seeded from `UnityEngine.Random.Range(int.MinValue, int.MaxValue)` at static init.

---

## Functions (Table Helpers)

**File:** `Math/Classes/Functions.cs`

Static methods mapping table operations for the expression evaluator:

| Method | Maps to |
|--------|---------|
| `TableLevel(data, value)` | `data.Table.CurrentLevel((int)value)` |
| `TableValue(data, value)` | `data.Table.CumulativeExperienceForLevel((int)value)` |
| `TableIncrement(data, value)` | `data.Table.ExperienceForLevel((int)value)` |
| `TableRatioForCurrentLevel(data, value)` | `data.Table.RatioFromCurrentLevel((int)value)` |
| `TableExpForCurrentLevel(data, value)` | `data.Table.ExperienceForCurrentLevel((int)value)` |
| `TableExpToNextLevel(data, value)` | `data.Table.ExperienceToNextLevel((int)value)` |

---

## EnablerFormula

**File:** `Classes/Enablers/EnablerFormula.cs`

`TEnablerValue<Formula>` used by `StatItem` to optionally override the formula at the Class level.
