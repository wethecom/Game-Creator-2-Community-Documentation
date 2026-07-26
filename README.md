# GameCreator Core Runtime API Documentation

**Root path:** `Assets/Plugins/GameCreator/Packages/Core/Runtime`

**Assembly:** `GameCreator.Runtime.Core`

This documentation covers all public APIs across 5 namespaces in the Core Runtime. Each doc covers interfaces, classes, structs, enums, and their public methods/properties/events.

---

## Namespace Index

| Namespace | Files | Doc | Description |
|---|---|---|---|
| `GameCreator.Runtime.Common` | ~400 | [Common.md](Common.md) | Foundation layer: input, audio, save/load, pooling, settings, spatial hash, state machine, serialization, UI bindings, polymorphism, utilities |
| `GameCreator.Runtime.Characters` | ~200+ | [Characters.md](Characters.md) | Character controller: kernel (player/motion/driver/facing/animim), combat, props, ragdoll, IK, animation, footsteps, interaction, skeleton |
| `GameCreator.Runtime.Cameras` | ~40 | [Cameras.md](Cameras.md) | Camera system: TCamera, ShotCamera, shot types (fixed/follow/3rd-person/1st-person), shot systems (zoom/look/noise/recoil), transitions, shake |
| `GameCreator.Runtime.Variables` | ~30 | [Variables.md](Variables.md) | Variable system: name/index-based variables, global/local, save/load, value types, detectors, list pickers |
| `GameCreator.Runtime.VisualScripting` | ~20 | [VisualScripting.md](VisualScripting.md) | Visual scripting: events, conditions, instructions, triggers, actions, hotspots, sequences, spots |

---

## How to Use These Docs

Each document is organized by:
1. **Architecture overview** — Shows how the pieces fit together.
2. **Namespace-level classes** — The main entry points.
3. **Subsystems** — Grouped by folder structure.
4. **File references** — Each documented type includes its source file path relative to the `Runtime/` directory.

---

## Quick Reference by Category

### Input
`Common.Input` — Keyboard, mouse, gamepad, touch. Properties system for binding.

### Audio
`Common.Audio.AudioManager` — 5 audio channels (SFX, Music, Ambient, Speech, UI). Volume persistence.

### Save/Load
`Common.Save.SaveLoadManager` — Subscribe via `IGameSave`. Storage backends + encryption.

### Characters
`Characters.Character` — The main component. Features: Combat, Props, Ragdoll, IK, Footsteps, Interaction, Jump, Dash, Busy.

### Cameras
`Cameras.TCamera` + `Cameras.ShotCamera` — Modular shot types with composable systems.

### Variables
`Variables.LocalNameVariables`, `Variables.GlobalNameVariables`, `Variables.LocalListVariables`, `Variables.GlobalListVariables` — Runtime data containers.

### Visual Scripting
`VisualScripting.Trigger`, `VisualScripting.Actions` — Event-driven logic without code.
