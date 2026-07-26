# GameCreator Runtime API Documentation

**Root source:** `Assets/Plugins/GameCreator/Packages/`

Full API reference for all GameCreator Runtime packages. Each doc covers interfaces, classes, structs, enums, and their public methods/properties/events.

---

## Core Package

The foundational runtime — always required.

| Doc | Namespace | Lines | Description |
|-----|-----------|-------|-------------|
| [README.md](README.md) | *(index)* | 54 | Master index with quick-reference links |
| [Common.md](Common.md) | `GameCreator.Runtime.Common` | 583 | Foundation: input, audio, save/load, pooling, settings, spatial hash, state machine, serialization, UI bindings, polymorphism, utilities |
| [Characters.md](Characters.md) | `GameCreator.Runtime.Characters` | 501 | Character controller: kernel (player/motion/driver/facing/animim), combat, props, ragdoll, IK, animation, footsteps, interaction, skeleton |
| [Cameras.md](Cameras.md) | `GameCreator.Runtime.Cameras` | 273 | Camera system: TCamera, ShotCamera, shot types, shot systems, transitions, shake, clip avoidance |
| [Variables.md](Variables.md) | `GameCreator.Runtime.Variables` | 526 | Variable system: name/index-based variables, global/local, save/load, value types, detectors, list pickers, polymorphism fields |
| [VisualScripting.md](VisualScripting.md) | `GameCreator.Runtime.VisualScripting` | 501 | Visual scripting: events, conditions, instructions, triggers, actions, hotspots, sequences, spots |

### Deep-Dive Guides

| Doc | Covers |
|-----|--------|
| [Instructions.md](Instructions.md) | Instruction base class, InstructionList execution loop, branching, async helpers, cancellation, built-in catalog (~250 instructions) |
| [TriggersEvents.md](TriggersEvents.md) | Trigger → Event → Conditions → Instructions pipeline, Event base class with 40+ lifecycle callbacks, built-in catalog (~60 events) |
| [Conditions.md](Conditions.md) | Condition base class with sign inversion, Branch/BranchList evaluation (AND/OR, first-match-wins), built-in catalog (~70 conditions) |
| [Properties.md](Properties.md) | PropertyGet/PropertySet architecture, 20 data types, 200+ source strategies, Args context |
| [Properties_Reference.md](Properties_Reference.md) | Complete constructor reference — every concrete Get/Set type with inline `new` examples |

---

## Optional Packages

10 additional packages, each in its own namespace. Click the package name for the full doc set.

| Package | Files | Docs | Description |
|---------|-------|------|-------------|
| [Alias](Packages/Alias/Alias.md) | 5 | 1 file | String-based GameObject ID aliasing |
| [Behavior](Packages/Behavior/Behavior.md) | 157 | 7 files | AI behavior graphs: Behavior Trees, Action Plans, State Machines, Utility Boards |
| [Dialogue](Packages/Dialogue/Dialogue.md) | 87 | 1 file | Branching dialogue with actors, expressions, choices, UI skins |
| [Inventory](Packages/Inventory/Inventory.md) | ~230 | 7 files | Full inventory: items, equipment, crafting, loot, merchants, currencies, UI |
| [Melee](Packages/Melee/Melee.md) | 149 | 4 files | Melee combat: stances, combos, skills, shields, strikers, trails |
| [Perception](Packages/Perception/Perception.md) | 108 | 6 files | AI perception: sight, hearing, smell, feel, awareness, evidence, scent |
| [Quests](Packages/Quests/Quests.md) | 109 | 5 files | Quest system: tasks, journal, POIs, state machine, UI |
| [Shooter](Packages/Shooter/Shooter.md) | 139 | 7 files | Shooter combat: firearms, aiming, biomechanics, sights, reloads, projectiles |
| [Stats](Packages/Stats/Stats.md) | ~175 | 8 files | RPG stats: attributes, stats, status effects, formulas, tables, UI |
| [Toasts](Packages/Toasts/Toasts.md) | 4 | 1 file | Toast notification UI system |

**Package index:** [Packages/_index.md](Packages/_index.md)

---

## Subsystem Map

```
Packages/
├── Core/
│   ├── Common/          → Common.md
│   ├── Characters/      → Characters.md
│   ├── Cameras/         → Cameras.md
│   ├── Variables/       → Variables.md
│   └── VisualScripting/ → VisualScripting.md
│       ├── Instructions/ → Instructions.md
│       ├── Events/       → TriggersEvents.md
│       ├── Conditions/   → Conditions.md
│       └── Properties/   → Properties.md, Properties_Reference.md (constructors)
│
├── Alias/               → Packages/Alias/Alias.md
├── Behavior/            → Packages/Behavior/ (7 files)
├── Dialogue/            → Packages/Dialogue/Dialogue.md
├── Inventory/           → Packages/Inventory/ (7 files)
├── Melee/               → Packages/Melee/ (4 files)
├── Perception/          → Packages/Perception/ (6 files)
├── Quests/              → Packages/Quests/ (5 files)
├── Shooter/             → Packages/Shooter/ (7 files)
├── Stats/               → Packages/Stats/ (8 files)
└── Toasts/              → Packages/Toasts/Toasts.md
```

---

## Quick Reference by Category

### Input
`Common.Input` — Keyboard, mouse, gamepad, touch. Properties system for binding.

### Audio
`Common.Audio.AudioManager` — 5 audio channels (SFX, Music, Ambient, Speech, UI). Volume persistence.

### Save/Load
`Common.Save.SaveLoadManager` — Subscribe via `IGameSave`. Storage backends + encryption.

### Characters & Combat
- **Characters:** `Characters.Character` — Full controller with kernel, combat, props, ragdoll, IK, footsteps, interaction, jump, dash
- **Melee:** `Melee.MeleeWeapon`, `Skill`, `Shield` — Stance-based melee with combos, strikers, trails
- **Shooter:** `Shooter.ShooterWeapon`, `Ammo`, `Sight` — Firearms with aim, biomechanics, reloads, projectiles

### AI & Perception
- **Behavior:** `Behavior.Processor` — Behavior Trees, Action Plans, State Machines, Utility Boards
- **Perception:** `Perception.Perception` — Sight, hearing, smell, feel sensors with awareness tracking

### Cameras
`Cameras.TCamera` + `Cameras.ShotCamera` — Modular shot types with composable systems.

### Dialogue
`Dialogue.Dialogue` — Branching dialogue with actors, expressions, choices, timed responses.

### Inventory & Economy
`Inventory.Bag`, `Inventory.Merchant` — Items, equipment, crafting, loot, currencies.

### Quests
`Quests.Journal` — Quest/task tracking with state machine, POIs, UI.

### Stats & Progression
`Stats.Traits` — Attributes, stats, status effects, formulas, progression tables.

### Variables
`Variables.LocalNameVariables`, `Variables.GlobalNameVariables`, `Variables.LocalListVariables`, `Variables.GlobalListVariables` — Runtime data containers.

### Visual Scripting
- [Instructions](Instructions.md) — Async instruction pipeline, branching, cancellation.
- [Triggers & Events](TriggersEvents.md) — Event-driven architecture, 40+ lifecycle callbacks.
- [Conditions](Conditions.md) — Condition evaluation, branches, AND/OR modes.
- [Properties](Properties.md) — Universal get/set system for 20 data types with 200+ sources.
- [Properties_Reference](Properties_Reference.md) — Complete constructor reference with inline examples for every concrete type.

---

## Document Format

Each document is organized as:

1. **Architecture overview** — ASCII diagram showing how pieces fit together.
2. **Namespace-level classes** — Main entry points.
3. **Subsystems** — Grouped by folder structure.
4. **File references** — Each documented type includes its source file path relative to the package's `Runtime/` folder.

---

*Source root:* `Assets/Plugins/GameCreator/Packages/`
