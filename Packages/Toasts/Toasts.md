# GameCreator.Runtime.Toasts API Reference

**Namespace:** `GameCreator.Runtime.Toasts`
**Assembly:** `GameCreator.Runtime.Toasts`

The Toasts system provides non-intrusive notification UI — short messages that appear temporarily on screen (e.g., achievement unlocked, quest updated, tutorial tip).

---

## Managers

### `ToastsManager`
- **File:** `Managers/ToastsManager.cs`
- **Singleton manager** that controls toast display queue.
- **Methods:**
  - `void Show(string text, Sprite icon, float duration)` — Show a toast notification.

---

## UI

### `ToastUI`
- **File:** `UI/ToastUI.cs`
- **Individual toast UI element.** Handles show/hide animation and auto-dismiss.

### `ToastsPanelUI`
- **File:** `UI/ToastsPanelUI.cs`
- **Container UI** that manages the toast queue and display area.

---

## Instructions

### `InstructionToastsPush`
- **File:** `Instructions/InstructionToastsPush.cs`
- **VisualScripting instruction** that pushes a new toast notification.
- **Parameters:** Text (string), Icon (Sprite), Duration (float).
