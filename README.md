# GameCreator 2 Community Documentation

Community-maintained, comprehensive API reference for [GameCreator 2](https://gamecreator.io) Runtime packages.

**60 files · ~18,000 lines · Covers 1 Core + 10 optional packages**

---

## Entry Points

| File | What |
|------|------|
| [Welcome.md](Welcome.md) | Full index with subsystem map, deep-dive links, and package doc links |
| [README.md](README.md) | You are here |

---

## Core Package (5 namespaces)

Always required. Every project has these.

| Namespace | Doc | Lines | Covers |
|-----------|-----|-------|--------|
| `Runtime.Common` | [Common.md](Common.md) | 583 | Input, Audio, Save/Load, Pooling, Settings, Spatial Hash, State Machine, Serialization, UI, Polymorphism |
| `Runtime.Characters` | [Characters.md](Characters.md) | 501 | Character controller — Kernel, Combat, Props, Ragdoll, IK, Animation, Footsteps, Interaction, Skeleton |
| `Runtime.Cameras` | [Cameras.md](Cameras.md) | 273 | TCamera, ShotCamera, all shot types, transitions, shake, clip avoidance |
| `Runtime.Variables` | [Variables.md](Variables.md) | 526 | Name/List variables, global/local, save/load, detectors, polymorphic fields |
| `Runtime.VisualScripting` | [VisualScripting.md](VisualScripting.md) | 501 | Events, Conditions, Instructions, Triggers, Hotspots, Sequences, Spots |

### Deep-Dive Guides (Visual Scripting)

| File | Lines | Covers |
|------|-------|--------|
| [Instructions.md](Instructions.md) | 350+ | Instruction base, InstructionList execution, branching, async helpers, cancellation, ~250 built-in instructions, programmatic usage |
| [TriggersEvents.md](TriggersEvents.md) | 340+ | Trigger pipeline, Event base with 40+ callbacks, custom event templates, runtime reconfiguration |
| [Conditions.md](Conditions.md) | 320+ | Condition base, sign inversion, Branch/BranchList evaluation, custom conditions, programmatic invocation |
| [Properties.md](Properties.md) | 420+ | PropertyGet/PropertySet architecture, 20 data types, 200+ source strategies, custom source/setter patterns |
| [Properties_Reference.md](Properties_Reference.md) | 590+ | Complete constructor reference — every concrete Get/Set type with inline `new` examples |

---

## Optional Packages (10 packages)

Each package adds its own namespace. Click the package doc for the full sub-file index.

| Package | Namespace | Files | Docs | First Doc |
|---------|-----------|-------|------|-----------|
| **Alias** | `Runtime.Alias` | 5 src | 1 file | [Alias.md](Packages/Alias/Alias.md) |
| **Behavior** | `Runtime.Behavior` | 157 src | 7 files | [Behavior.md](Packages/Behavior/Behavior.md) |
| **Dialogue** | `Runtime.Dialogue` | 87 src | 1 file | [Dialogue.md](Packages/Dialogue/Dialogue.md) |
| **Inventory** | `Runtime.Inventory` | ~230 src | 7 files | [Inventory.md](Packages/Inventory/Inventory.md) |
| **Melee** | `Runtime.Melee` | 149 src | 4 files | [Melee.md](Packages/Melee/Melee.md) |
| **Perception** | `Runtime.Perception` | 108 src | 6 files | [Perception.md](Packages/Perception/Perception.md) |
| **Quests** | `Runtime.Quests` | 109 src | 5 files | [Quests.md](Packages/Quests/Quests.md) |
| **Shooter** | `Runtime.Shooter` | 139 src | 7 files | [Shooter.md](Packages/Shooter/Shooter.md) |
| **Stats** | `Runtime.Stats` | ~175 src | 8 files | [Stats.md](Packages/Stats/Stats.md) |
| **Toasts** | `Runtime.Toasts` | 4 src | 1 file | [Toasts.md](Packages/Toasts/Toasts.md) |

Full package index: [Packages/_index.md](Packages/_index.md)

---

## Directory Tree

```
Docs/
├── Welcome.md                          # Main entry point
├── README.md                           # This file
│
├── Common.md                           # Foundation
├── Characters.md                       # Character controller
├── Cameras.md                          # Camera system
├── Variables.md                        # Variable system
├── VisualScripting.md                  # Visual scripting overview
│
├── Instructions.md                     # Deep-dive: Instructions
├── TriggersEvents.md                   # Deep-dive: Triggers & Events
├── Conditions.md                       # Deep-dive: Conditions
├── Properties.md                       # Deep-dive: Properties
├── Properties_Reference.md             # Deep-dive: Property constructors
│
└── Packages/
    ├── _index.md                       # Package master index
    ├── Alias/     →  Alias.md
    ├── Behavior/  →  (7 files)
    ├── Dialogue/  →  Dialogue.md
    ├── Inventory/ →  (7 files)
    ├── Melee/     →  (4 files)
    ├── Perception/ → (6 files)
    ├── Quests/    →  (5 files)
    ├── Shooter/   →  (7 files)
    ├── Stats/     →  (8 files)
    └── Toasts/    →  Toasts.md
```

---

## Quick Reference by Category

| Category | Key Namespace | Entry Point |
|----------|--------------|-------------|
| AI & Behavior | `Behavior` | Processor, Behavior Trees, Action Plans, State Machines, Utility Boards |
| Audio | `Common` | AudioManager, 5 channels, Mixer, Volume persistence |
| Cameras | `Cameras` | TCamera, ShotCamera, 15 shot types, composable systems |
| Characters | `Characters` | Character, Kernel, Combat, Ragdoll, IK, Interaction |
| Combat (Melee) | `Melee` | MeleeWeapon, Skill, Shield, Stances, Combos, Trails |
| Combat (Shooter) | `Shooter` | ShooterWeapon, Ammo, Sight, Aim, Biomechanics, Projectiles |
| Dialogue | `Dialogue` | Dialogue, Actor, Expression, Choice, UI |
| Input | `Common` | Keyboard, Mouse, Gamepad, Touch, Input Assets |
| Interaction | `VisualScripting` | Hotspot, Spot, Trigger |
| Inventory | `Inventory` | Bag, Item, Equipment, Merchant, Loot, Crafting |
| Perception | `Perception` | Sensor, Sight, Hearing, Smell, Feel, Awareness, Evidence |
| Properties | `Common/VisualScripting` | PropertyGet/Set, 20 types, 200+ sources |
| Quests | `Quests` | Journal, Quest, Task, POI, State Machine |
| Save/Load | `Common` | SaveLoadManager, IGameSave, Slots, Encryption |
| Stats & Progression | `Stats` | Traits, Stat, Attribute, StatusEffect, Formula, Table |
| Variables | `Variables` | Local/Global Name/List variables, Detectors |
| Visual Scripting | `VisualScripting` | Trigger, Event, Condition, Instruction, Sequence, Spot |

---

## Conventions

Every doc follows the same layout:
1. **ASCII architecture diagram**
2. **Subsystem tables** with file references (relative to `Runtime/`)
3. **Public API**: methods, properties, events, fields
4. **Type hierarchies** showing inheritance/implementation
5. **Interfaces** with implementers listed

---

*Source root:* `Assets/Plugins/GameCreator/Packages/`
