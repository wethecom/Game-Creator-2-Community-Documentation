# Triggers & Events — How They Work

**Namespace:** `GameCreator.Runtime.VisualScripting`

Triggers are the `MonoBehaviour` hosts that wire an **Event** → optional **Conditions** (BranchList) → **Instructions** (InstructionList) pipeline. Events are the "what triggers this logic?" — they listen for a specific game condition and fire the trigger.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                  Trigger : BaseActions, ISignalReceiver            │
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────┐ │
│  │     Event        │  │  BranchList       │  │ InstructionList  │ │
│  │ (what triggers?) │─▶│ (conditions met?) │─▶│ (what happens?) │ │
│  └──────────────────┘  └──────────────────┘  └─────────────────┘ │
│                                                                   │
│  Routes all MonoBehaviour lifecycle callbacks → Event virtuals     │
└──────────────────────────────────────────────────────────────────┘
```

### Components That Use This Pattern

| Component | Base | File | Description |
|---|---|---|---|
| `Trigger` | `BaseActions` | `Components/Trigger.cs` | Full pipeline: Event + Conditions + Instructions |
| `Actions` | `BaseActions` | `Components/Actions.cs` | Instructions only, manual invocation |
| `Conditions` | `BaseActions` | `Components/Conditions.cs` | BranchList only, evaluates conditions |
| `Hotspot` | `BaseActions` | `Components/Hotspot.cs` | Interaction host with Spots |

---

## Base: `BaseActions`

**File:** `Components/Base/BaseActions.cs`

Abstract base for all action-hosting components. Provides:

| Method | Description |
|---|---|
| `Invoke(GameObject self = null)` | Public entry point. Creates `Args` from `self` and calls `ExecInstructions` |
| `ExecInstructions()` | Runs the instruction list with empty args |
| `ExecInstructions(Args args)` | Runs with custom args |
| `StopExecInstructions()` | Cancels execution |

---

## Trigger

**File:** `Components/Trigger.cs`

### What It Is

The **primary** component for event-driven gameplay logic. Implements `IPointerEnterHandler`, `IPointerExitHandler`, `ISelectHandler`, `IDeselectHandler`, `ISignalReceiver` — routes all Unity events to the attached `Event`.

### Properties

| Property | Type | Description |
|---|---|---|
| `IsExecuting` | `bool` | Whether instructions are currently running |

### Methods

| Method | Description |
|---|---|
| `Invoke(GameObject self)` | Fire execution with optional self reference |
| `Execute(Args args)` | Run with full args |
| `Execute(GameObject target)` | Run with target = args.self |
| `Execute()` | Run with null target |
| `Cancel()` | Stop execution |
| `RequireRigidbody()` | Ensure a Rigidbody exists (used by physics events) |
| `OnReceiveCommand(CommandArgs)` | Handle console commands |
| `Reconfigure(Trigger, Event, InstructionList)` | Static — swap event + instructions at runtime |

### Events

| Event | Fired |
|---|---|
| `EventBeforeExecute` | Before execution begins |
| `EventAfterExecute` | After execution completes |

### How Trigger Routes Events to Event

The `Trigger` MonoBehaviour overrides **all** Unity lifecycle callbacks and forwards them to the attached `Event` object:

```
Awake → Event.OnAwake(trigger)
Start → Event.OnStart(trigger)
OnEnable → Event.OnEnable(trigger)
OnDisable → Event.OnDisable(trigger)
OnDestroy → Event.OnDestroy(trigger)
Update → Event.OnUpdate(trigger)
LateUpdate → Event.OnLateUpdate(trigger)
FixedUpdate → Event.OnFixedUpdate(trigger)

OnCollisionEnter → Event.OnCollisionEnter3D(trigger, collision)
OnTriggerEnter → Event.OnTriggerEnter3D(trigger, collider)
OnMouseDown → Event.OnMouseDown(trigger)
... (all 40+ callbacks)
```

This means **Events only need to override the callback they care about** — the Trigger handles all the MonoBehaviour plumbing.

### Execution Flow When Event Fires

```
Event detects condition → calls m_Trigger.Execute(args) or m_Trigger.Invoke(self)
  └─ Trigger.Execute(args)
       ├─ Fire EventBeforeExecute
       ├─ if BranchList exists → evaluate conditions
       │    ├─ if all pass → run corresponding InstructionList
       │    └─ if none pass → stop
       ├─ else → run main InstructionList directly
       ├─ Fire EventAfterExecute
       └─ Complete
```

---

## Event

**File:** `Events/Event.cs`

### What It Is

The **abstract base class** for all trigger events. Not a MonoBehaviour — it's a serializable polymorphic object that lives inside a Trigger. It defines *when* logic should run.

### Properties

| Property | Type | Description |
|---|---|---|
| `RequiresCollider` | `bool` | If true, Trigger auto-adds a Collider |
| `RequiresComponent` | `Type` | If set, Trigger auto-adds this component |
| `Self` | `GameObject` | Shortcut to `m_Trigger.gameObject` |
| `IsActive` | `bool` | Shortcut to `m_Trigger.isActiveAndEnabled` |

### Callback Catalog

All callbacks are `protected internal virtual` — Events override only the ones they need.

**Lifecycle:** `OnAwake` · `OnStart` · `OnEnable` · `OnDisable` · `OnDestroy`

**Update:** `OnUpdate` · `OnLateUpdate` · `OnFixedUpdate`

**Application:** `OnApplicationFocus` · `OnApplicationPause` · `OnApplicationQuit`

**Physics 3D:** `OnCollisionEnter3D` · `OnCollisionExit3D` · `OnCollisionStay3D` · `OnTriggerEnter3D` · `OnTriggerExit3D` · `OnTriggerStay3D` · `OnJointBreak3D`

**Physics 2D:** `OnCollisionEnter2D` · `OnCollisionExit2D` · `OnCollisionStay2D` · `OnTriggerEnter2D` · `OnTriggerExit2D` · `OnTriggerStay2D` · `OnJointBreak2D`

**Input:** `OnMouseDown` · `OnMouseUp` · `OnMouseUpAsButton` · `OnMouseEnter` · `OnMouseOver` · `OnMouseExit` · `OnMouseDrag`

**UI:** `OnPointerEnter` · `OnPointerExit` · `OnSelect` · `OnDeselect`

**Gizmos:** `OnDrawGizmos` · `OnDrawGizmosSelected`

**Custom:** `OnReceiveSignal` · `OnReceiveCommand` · `OnInteract`

---

## Common Event Patterns

### Input Events

Input events follow a template hierarchy:

```
EventOnInputButton (wraps InputPropertyButton)
  └─ TEventButton
       └─ listens to button press/release/long-press
       └─ fires m_Trigger.Execute when triggered

TEventMouse
  └─ EventOnCursorClick (mouse position + button)

TEventTouch
  └─ EventOnTouch

TEventValue
  └─ EventOnInputFlick (swipe gesture)
```

### Physics Events

```
TEventPhysics
  ├─ EventCollideWith (OnCollisionEnter, filtered by tag/layer)
  ├─ EventCollideExitWith (OnCollisionExit)
  ├─ EventTriggerEnter
  ├─ EventTriggerExit
  ├─ EventTriggerEnterTag
  ├─ EventTriggerExitTag
  └─ EventTriggerStay
```

Each subscribes to the corresponding physics callback and fires `m_Trigger.Execute(target)`.

### Character Events

```
TEventCharacter (abstract)
  └─ binds to a Character component via PropertyGetGameObject
  └─ listens to Character events (EventDie, EventJump, etc.)

Concrete examples:
  EventCharacterOnDie → subscribes to character.EventDie
  EventCharacterOnJump → subscribes to character.EventJump
  EventCharacterOnLand → subscribes to character.EventLand
  EventCharacterOnDash → subscribes to character dash events
  EventCharacterOnStep → subscribes to footstep events
```

### Lifecycle Events

The simplest events — override a lifecycle callback and fire:

| Event | Fires On |
|---|---|
| `EventOnStart` | First frame |
| `EventOnEnable` | Component enabled |
| `EventOnDisable` | Component disabled |
| `EventOnUpdate` | Every frame |
| `EventOnLateUpdate` | Every frame (after Update) |
| `EventOnFixedUpdate` | Every fixed timestep |
| `EventOnInterval` | Every N seconds |
| `EventOnInvoke` | Manual invocation only |
| `EventOnBecomeVisible` | Renderer becomes visible |
| `EventOnBecomeInvisible` | Renderer becomes invisible |

---

## How to Write a Custom Event

### Template: Minimal (override a lifecycle callback)

```csharp
using GameCreator.Runtime.Common;
using GameCreator.Runtime.VisualScripting;
using UnityEngine;

[Title("On Interval Custom")]
[Category("Custom/Timing")]
[Description("Executes every N seconds, configurable")]
[Image(typeof(IconTimer), ColorTheme.Type.Blue)]

public class EventOnIntervalCustom : Event
{
    [SerializeField] private PropertyGetDecimal m_Interval = new PropertyGetDecimal(1f);

    private float m_NextTime;

    protected internal override void OnUpdate(Trigger trigger)
    {
        base.OnUpdate(trigger);
        if (Time.time < this.m_NextTime) return;

        this.m_NextTime = Time.time + (float)this.m_Interval.Get(
            new Args(this.Self)
        );
        _ = m_Trigger.Execute(this.Self);
    }
}
```

### Template: Subscribe to External C# Events

```csharp
[Title("On Health Changed")]
[Category("Custom/Stats")]
[Description("Executes when the target's health value changes")]
[Image(typeof(IconHeart), ColorTheme.Type.Red)]

public class EventOnHealthChanged : Event
{
    [SerializeField] private PropertyGetGameObject m_Target = new PropertyGetGameObject();

    private Traits m_Traits;
    private RuntimeStat m_HealthStat;

    protected internal override void OnAwake(Trigger trigger)
    {
        base.OnAwake(trigger);
        this.UpdateSubscription();
    }

    protected internal override void OnUpdate(Trigger trigger)
    {
        base.OnUpdate(trigger);
        // Re-subscribe if the target changed
        this.UpdateSubscription();
    }

    private void UpdateSubscription()
    {
        GameObject target = this.m_Target.Get(new Args(this.Self));
        if (target == null) return;

        Traits traits = target.Get<Traits>();
        if (traits == this.m_Traits) return;

        // Unsubscribe from old
        if (this.m_HealthStat != null)
            this.m_HealthStat.EventChange -= OnHealthChanged;

        // Subscribe to new
        this.m_Traits = traits;
        this.m_HealthStat = traits?.RuntimeStats?.Get("health");
        if (this.m_HealthStat != null)
            this.m_HealthStat.EventChange += OnHealthChanged;
    }

    private void OnHealthChanged(float prev, float current)
    {
        Args args = new Args(this.Self, this.m_Traits.gameObject);
        args.ChangeTarget(this.m_Traits.gameObject);
        _ = m_Trigger.Execute(args);
    }

    protected internal override void OnDestroy(Trigger trigger)
    {
        base.OnDestroy(trigger);
        if (this.m_HealthStat != null)
            this.m_HealthStat.EventChange -= OnHealthChanged;
    }
}
```

### Template: Custom Event With Collider Requirements

```csharp
[Title("On Object Entered Zone (Tag Filter)")]
[Category("Custom/Physics")]
[Description("Executes when an object with a specific tag enters the trigger")]
[Image(typeof(IconCollider), ColorTheme.Type.Green)]

public class EventOnTaggedEnter : Event
{
    [SerializeField] private TagValue m_Tag = new TagValue();

    public override bool RequiresCollider => true;

    protected internal override void OnTriggerEnter3D(Trigger trigger, Collider collider)
    {
        base.OnTriggerEnter3D(trigger, collider);
        if (collider.CompareTag(this.m_Tag.Value))
        {
            _ = m_Trigger.Execute(collider.gameObject);
        }
    }

    protected internal override void OnTriggerEnter2D(Trigger trigger, Collider2D collider)
    {
        base.OnTriggerEnter2D(trigger, collider);
        if (collider.CompareTag(this.m_Tag.Value))
        {
            _ = m_Trigger.Execute(collider.gameObject);
        }
    }
}
```

### Template: Event With Signal Receiver

```csharp
[Title("On Signal Received")]
[Category("Custom/Logic")]
[Description("Executes when a specific signal is received")]
[Image(typeof(IconSignal), ColorTheme.Type.Yellow)]

public class EventOnCustomSignal : Event
{
    [SerializeField] private PropertyGetString m_Signal = new PropertyGetString("my_signal");

    protected internal override void OnReceiveSignal(Trigger trigger, SignalArgs signal)
    {
        base.OnReceiveSignal(trigger, signal);
        string expected = this.m_Signal.Get(new Args(this.Self));
        if (signal.Signal == expected)
        {
            _ = m_Trigger.Execute(signal.Target ?? this.Self);
        }
    }
}
```

### Calling Events Programmatically (Without Trigger Component)

You can bypass the visual scripting pipeline entirely and invoke instruction lists directly:

```csharp
public class RuntimeTriggerExample : MonoBehaviour
{
    public async void SelfContainedSequence()
    {
        // Build args
        Args args = new Args(gameObject);

        // Conditional branch
        BranchList branches = new BranchList(
            new Branch(
                new ConditionList(
                    new ConditionIsActive
                    {
                        m_Target = new PropertyGetGameObject(targetObject)
                    }
                ),
                new InstructionList(
                    new InstructionCommonDebugComment { Comment = "Active!" }
                )
            )
        );

        // Evaluate branches
        bool matched = branches.Evaluate(args);
        if (!matched)
        {
            // Fallback logic
            new InstructionCommonDebugComment { Comment = "Inactive!" }
                .Schedule(args, null);
        }
    }
}
```

### Runtime Trigger Reconfiguration

You can swap an existing Trigger's event and instructions at runtime using `Trigger.Reconfigure`:

```csharp
Trigger trigger = GetComponent<Trigger>();

// Build new event
EventOnIntervalCustom intervalEvent = new EventOnIntervalCustom
{
    m_Interval = new PropertyGetDecimal(0.5f)
};

// Build new instruction list
InstructionList instructions = new InstructionList(
    new InstructionCommonDebugComment { Comment = "tick" }
);

// Swap in-place
trigger.Reconfigure(trigger, intervalEvent, instructions);
// This preserves the same Trigger component on the GameObject
// but changes what event fires and what instructions run.
```

### Trigger Events

The Trigger fires two events you can subscribe to:

```csharp
Trigger trigger = GetComponent<Trigger>();

trigger.EventBeforeExecute += () => Debug.Log("About to execute!");
trigger.EventAfterExecute  += () => Debug.Log("Execution complete!");
```

---

## Built-in Event Catalog

### Audio — `Events/Collection/Audio/`
`EventOnVolumeMasterChange` · `EventOnVolumeMusicChange` · `EventOnVolumeSFXChange` · `EventOnVolumeSpeechChange` · `EventOnVolumeAmbientChange` · `EventOnVolumeUIChange`

### Cameras — `Events/Collection/Cameras/`
`EventOnCameraChange` · `EventOnCameraShotActivate` · `EventOnCameraShotDeactivate`

### Characters — `Events/Collection/Characters/`
`EventCharacterInvincibility` · `EventCharacterOnBecomeNPC` · `EventCharacterOnBecomePlayer` · `EventCharacterOnChangeModel` · `EventCharacterOnDash` · `EventCharacterOnDefenseChange` · `EventCharacterOnDie` · `EventCharacterOnDodge` · `EventCharacterOnJump` · `EventCharacterOnLand` · `EventCharacterOnPoiseBreak` · `EventCharacterOnPoiseChange` · `EventCharacterOnRecoverRagdoll` · `EventCharacterOnRevive` · `EventCharacterOnStartRagdoll` · `EventCharacterOnStep` · `EventCharacterOnTarget`

### Input — `Events/Collection/Input/`
`EventOnCursorClick` · `EventOnInputButton` · `EventOnInputFlick` · `EventOnTouch`

### Interaction — `Events/Collection/Interaction/`
`EventCharacterOnBlurInteractive` · `EventCharacterOnFocusInteractive` · `EventCharacterOnInteract`

### Lifecycle — `Events/Collection/Lifecycle/`
`EventOnAppFocus` · `EventOnAppPause` · `EventOnAppQuit` · `EventOnBecomeInvisible` · `EventOnBecomeVisible` · `EventOnDisable` · `EventOnEnable` · `EventOnFixedUpdate` · `EventOnInterval` · `EventOnInvoke` · `EventOnLateUpdate` · `EventOnStart` · `EventOnUpdate`

### Logic — `Events/Collection/Logic/`
`EventOnHotspotActivate` · `EventOnHotspotDeactivate` · `EventOnReceiveSignal`

### Physics — `Events/Collection/Physics/`
`EventCollideWith` · `EventCollideExitWith` · `EventTriggerEnter` · `EventTriggerEnterTag` · `EventTriggerExit` · `EventTriggerExitTag` · `EventTriggerStay`

### Storage — `Events/Collection/Storage/`
`EventOnDelete` · `EventOnLoad` · `EventOnSave`

### UI — `Events/Collection/UI/`
`EventUIOnHoverEnter` · `EventUIOnHoverExit` · `EventUIOnSelect` · `EventUIOnDeselect`

### Variables — `Events/Collection/Variables/`
`EventOnVariableGlobalNameChange` · `EventOnVariableGlobalListChange` · `EventOnVariableLocalNameChange` · `EventOnVariableLocalListChange`
