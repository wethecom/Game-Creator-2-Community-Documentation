# GameCreator Packages — API Documentation

All 10 optional GameCreator packages, organized alphabetically. Each package has its own namespace (`GameCreator.Runtime.<Package>`) and assembly.

---

| Package | Files | Docs | Description |
|---------|-------|------|-------------|
| [Alias](Alias/Alias.md) | 5 | 1 file | String-based GameObject ID aliasing |
| [Behavior](Behavior/Behavior.md) | 157 | 7 files | AI behavior graphs: Behavior Trees, Action Plans, State Machines, Utility Boards |
| [Dialogue](Dialogue/Dialogue.md) | 87 | 1 file | Branching dialogue system with actors, expressions, choices, UI skins |
| [Inventory](Inventory/Inventory.md) | ~230 | 7 files | Full inventory: items, equipment, crafting, loot, merchants, currencies, UI |
| [Melee](Melee/Melee.md) | 149 | 4 files | Melee combat: stances, combos, skills, shields, strikers, trails, cameras |
| [Perception](Perception/Perception.md) | 108 | 6 files | AI perception: sight, hearing, smell, feel, awareness, evidence, scent |
| [Quests](Quests/Quests.md) | 109 | 5 files | Quest system: tasks, journal, POIs, state machine, UI |
| [Shooter](Shooter/Shooter.md) | 139 | 7 files | Shooter combat: firearms, aiming, biomechanics, sights, reloads, projectiles |
| [Stats](Stats/Stats.md) | ~175 | 8 files | RPG stats: attributes, stats, status effects, formulas, tables, UI |
| [Toasts](Toasts/Toasts.md) | 4 | 1 file | Toast notification UI system |

---

## Shared Architecture Patterns

All packages follow the same conventions:

- **Namespace:** `GameCreator.Runtime.<PackageName>`
- **Assembly:** `GameCreator.Runtime.<PackageName>` (asmdef in `Runtime/`)
- **Editor assembly:** `GameCreator.Editor.<PackageName>` (asmdef in `Editor/`)
- **ScriptableObjects:** Data assets created via `Assets > Create > Game Creator > ...`
- **VisualScripting:** Each package provides Events, Conditions, and Instructions under `VisualScripting/`
- **Properties:** Each package provides `PropertyGet*` / `PropertySet*` types under `Properties/`
- **UI:** UI components under `UI/` or `UI/UnityUI/` bind to runtime data

---

**Total: ~1,163+ source files across 10 packages, documented in ~47 files.**
