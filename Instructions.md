# Instructions — How They Work

**Namespace:** `GameCreator.Runtime.VisualScripting`

Instructions are the "action" primitives in GameCreator's Visual Scripting system. They are the things that *happen* when an event fires and conditions pass. Each instruction is a single async operation — move a character, play a sound, set a variable, change a camera.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Instruction (abstract)                  │
│  Extends TPolymorphicItem<Instruction>                       │
│                                                              │
│  +Schedule(Args, InstructionList) → InstructionResult        │
│  +Run(Args) → Task (abstract)                                │
│  +NextFrame() / +Time(dur) / +While(fn) / +Until(fn)        │
│  -NextInstruction (index offset for branching)                │
└─────────────────────────────────────────────────────────────┘
                          │ 1..*
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    InstructionList                            │
│  TPolymorphicList<Instruction>, ICancellable                 │
│                                                              │
│  +Run(Args, ICancellable, fromIndex) → Task                  │
│  +Cancel()                                                   │
│  +Length / +RunningIndex / +IsRunning / +IsStopped            │
│  Events: EventStartRunning, EventEndRunning, EventRunInstruction    │
└─────────────────────────────────────────────────────────────┘
```

---

## Base Class: `Instruction`

**File:** `Instructions/Instruction.cs`

### Lifecycle

The core entry point is `Schedule()`, called by the parent `InstructionList`:

```
InstructionList.Run()
  └─ for each instruction index:
       └─ Instruction.Schedule(args, parent)
            ├─ Reset NextInstruction = 1
            ├─ Debug.Break() if breakpoint set
            ├─ if enabled → await Run(args)
            └─ return InstructionResult
```

### Async Helpers

| Method | Behavior |
|---|---|
| `NextFrame()` | Yields execution for one frame |
| `Time(duration)` | Waits for `duration` seconds (using `DefaultTime` mode) |
| `Time(duration, timeMode)` | Waits with a specific time mode (game time / unscaled) |
| `While(Func<bool>)` | Loops while the predicate returns true; yields each frame |
| `Until(Func<bool>)` | Waits until the predicate returns true; yields each frame |

All helpers check `IsCanceled` at each yield point, supporting cooperative cancellation.

### Branching Control

After `Run()` completes, the instruction can control flow via `NextInstruction`:

| Value | Behavior |
|---|---|
| `1` (default) | Proceed to the *next* instruction in the list |
| `int.MaxValue` | Returns `InstructionResult.Stop` → halts the entire list |
| any other N | Jumps forward/back by N positions |

### Cancellation

- `Parent.IsCancelled` — checked at every yield point in async helpers.
- `AsyncManager.ExitRequest` — global exit flag also triggers cancellation.
- `this.Breakpoint` — inherited from `TPolymorphicItem`; set in the Inspector to trigger `Debug.Break()`.

---

## Instruction List

**File:** `Instructions/InstructionList.cs`

### What It Is

A serializable list of `Instruction` objects. It implements `ICancellable` so it can be nested inside other cancellable operations (e.g., a Trigger).

### Execution Flow

```
Run(args, cancellable, fromIndex):
  1. Guard: if already running, return immediately (no re-entrancy).
  2. Set IsRunning = true, fire EventStartRunning.
  3. Loop: while RunningIndex < Length:
     a. Check IsCancelled → stop if true.
     b. Skip null entries.
     c. Fire EventRunInstruction(index) for UI/debugging.
     d. Call instruction.Schedule(args, this).
     e. If result.DontContinue → stop.
     f. RunningIndex += result.NextInstruction.
  4. Set IsRunning = false, fire EventEndRunning.
```

### Key Properties

| Property | Type | Description |
|---|---|---|
| `Length` | `int` | Total number of instructions |
| `IsRunning` | `bool` | Whether execution is in progress |
| `IsStopped` | `bool` | Whether execution was cancelled |
| `IsCancelled` | `bool` | `IsStopped || (Cancellable?.IsCancelled ?? false)` |
| `RunningIndex` | `int` | Index of the currently executing instruction |

### Events

| Event | Args | When Fired |
|---|---|---|
| `EventStartRunning` | — | Execution begins |
| `EventEndRunning` | — | Execution completes or is stopped |
| `EventRunInstruction` | `int index` | Each instruction before it runs |

---

## Instruction Result

**File:** `Instructions/Helpers/InstructionResult.cs`

A simple value object with two fields:

| Field | Meaning |
|---|---|
| `NextInstruction` | The index offset for the next instruction |
| `DontContinue` | If `true`, the entire InstructionList stops immediately |

### Static Factory Methods

| Method | NextInstruction | DontContinue | Effect |
|---|---|---|---|
| `InstructionResult.Default` | 1 | false | Continue to next instruction |
| `InstructionResult.Stop` | 1 | true | Halt execution |
| `InstructionResult.JumpTo(N)` | N | false | Skip N positions |

---

## How to Write a Custom Instruction

### Template: Minimal

```csharp
using System.Threading.Tasks;
using GameCreator.Runtime.Common;
using GameCreator.Runtime.VisualScripting;
using UnityEngine;

[Title("Log Message")]
[Category("Debug/Log")]
[Description("Prints a message to the console")]
[Image(typeof(IconMessage), ColorTheme.Type.Yellow)]
public class InstructionLogMessage : Instruction
{
    [SerializeField] private PropertyGetString m_Message = new PropertyGetString("Hello!");

    protected override Task Run(Args args)
    {
        string msg = this.m_Message.Get(args);
        Debug.Log(msg);
        return DefaultResult;
    }
}
```

### Template: Full Featured (with branching, parameters, serialization)

```csharp
using System.Threading.Tasks;
using GameCreator.Runtime.Common;
using GameCreator.Runtime.VisualScripting;
using UnityEngine;

[Title("Spawn Prefab At Position")]
[Category("GameObjects/Spawn")]
[Description("Instantiates a prefab at the specified position after an optional delay")]
[Image(typeof(IconCubeSolid), ColorTheme.Type.Green)]
[Keywords("Create", "Instantiate", "Summon")]

public class InstructionSpawnPrefab : Instruction
{
    // ── Serialized parameters (shown in Inspector) ────────────
    [SerializeField] private PropertyGetGameObject m_Prefab   = new PropertyGetGameObject();
    [SerializeField] private PropertyGetPosition  m_Position  = new PropertyGetPosition();
    [SerializeField] private PropertyGetDecimal   m_Delay     = new PropertyGetDecimal(0f);

    // ── Execution ─────────────────────────────────────────────
    protected override async Task Run(Args args)
    {
        // Resolve all property values from the Args context
        GameObject prefab = this.m_Prefab.Get(args);
        Vector3    pos    = this.m_Position.Get(args);
        float      delay  = (float) this.m_Delay.Get(args);

        if (prefab == null)
        {
            Debug.LogWarning("SpawnPrefab: no prefab assigned");
            this.NextInstruction = 1;  // skip to next instruction
            return;
        }

        // Wait for the delay (supports cancellation)
        if (delay > 0f) await this.Time(delay);

        // Spawn via the pool system if available
        GameObject instance = PoolManager.Instance?.Pick(
            prefab, pos, Quaternion.identity
        ) ?? Object.Instantiate(prefab, pos, Quaternion.identity);

        // Store the instance so later instructions can use it
        args.Target = instance;
    }
}
```

### Template: Using Async Helpers (Timing, Loops)

```csharp
// ── Wait for N seconds ──
await this.Time(2.5f);                           // 2.5 game-seconds

// ── Wait with custom time mode ──
await this.Time(1f, new TimeMode(TimeMode.UpdateMode.UnscaledTime));

// ── Wait one frame ──
await this.NextFrame();

// ── Wait while a condition is true ──
await this.While(() => someObject.activeSelf);   // yields every frame

// ── Wait until a condition is true ──
await this.Until(() => health <= 0f);

// ── Cancel-aware loops ──
float elapsed = 0f;
while (elapsed < duration && !this.IsCanceled)
{
    DoSomethingContinuous(elapsed / duration);
    elapsed += Time.deltaTime;
    await this.NextFrame();
}
```

### Template: Branching (changing NextInstruction)

```csharp
protected override async Task Run(Args args)
{
    int health = (int)this.m_Health.Get(args);

    if (health <= 0)
    {
        // Skip the next 3 instructions (e.g., damage FX, knockback, stun)
        this.NextInstruction = 4;
    }
    // else default: proceed to next instruction normally
}
```

### Calling Instructions From Code

You don't have to use the visual scripting editor — you can build and run an `InstructionList` entirely in code:

```csharp
using GameCreator.Runtime.VisualScripting;
using GameCreator.Runtime.Common;
using UnityEngine;

public class MyRuntimeSequence : MonoBehaviour
{
    private InstructionList m_Sequence;

    private void Start()
    {
        // Build an instruction list programmatically
        m_Sequence = new InstructionList(
            new InstructionLogMessage
            {
                m_Message = new PropertyGetString("Sequence started!")
            },
            new InstructionSpawnPrefab
            {
                m_Prefab  = new PropertyGetGameObject(myPrefab),
                m_Position = PropertyGetPosition.Create(mySpawnPoint.position),
                m_Delay    = new PropertyGetDecimal(0.5),
            },
            new InstructionCommonDebugComment
            {
                Comment = "Spawn complete"
            }
        );

        // Subscribe to lifecycle events
        m_Sequence.EventStartRunning += () => Debug.Log("Sequence started");
        m_Sequence.EventEndRunning   += () => Debug.Log("Sequence ended");
    }

    public async void PlaySequence()
    {
        Args args = new Args(gameObject, gameObject); // self, target
        await m_Sequence.Run(args);
        Debug.Log("Sequence complete!");
    }

    public void CancelSequence()
    {
        m_Sequence.Cancel();
    }
}
```

### Running Instructions Within Other Instructions

Use `RunnerInstructionsList` to run a sub-list:

```csharp
[Serializable]
public class SubInstructionList
{
    [SerializeReference] private Instruction[] m_Instructions = Array.Empty<Instruction>();
}

protected override async Task Run(Args args)
{
    RunnerInstructionsList runner = new RunnerInstructionsList(m_SubList);
    await runner.Run(args);
}
```

---

## Built-in Instruction Catalog

### Cameras — `Instructions/Collection/Cameras/`

**Shot Switching:**
`InstructionCameraShotChange` · `InstructionCameraShotRevertPrevious`

**Camera Properties:**
`InstructionCameraSmoothTime` · `InstructionCameraSize` · `InstructionCameraProjection` · `InstructionCameraFOV` · `InstructionCameraCullingMask` · `InstructionShotSetMain`

**Shakes:**
`InstructionCameraShakeBurst` · `InstructionCameraShakeSustain` · `InstructionCameraStopBursts` · `InstructionCameraStopSustain`

**Shot Settings** (~36 instructions):
Anchor (Distance, Offset, Target) · Animation (Duration) · FirstPerson (Bone, MaxPitch, Sensitivity, SmoothTime, Target) · Follow (Distance, Target) · HeadBobbing (Enable) · HeadLeaning (Enable) · LockOn (Anchor, Distance, Offset) · Look (Enable, Offset, Target) · Noise · Peek · ThirdPerson (Alignment, ChangeAim, MaxPitch, Sensitivity) · Track · Zoom (MinDistance, SmoothTime, Value)

### Characters — `Instructions/Collection/Characters/`

**Animation:** `InstructionCharacterEnterState` · `Gesture` · `SmoothTime` · `StateWeight` · `StopGesture` · `StopState`

**Busy:** `SetAvailable` · `SetBusy`

**Combat:** `AddCandidateTarget` · `ClearTarget` · `RemoveCandidateTarget` · `SetInvincible` · `SetPoise` · `SetTarget` · `TargetsClosest/Direction/Next/Previous` · `CycleTargetInList`

**Footsteps:** `ChangeFootsteps` · `FootstepsActive` · `PlayFootstep` · `SetFulcrum`

**IK:** `IKFeetActive` · `IKLeanActive` · `IKLookActive/Clear/Start/Stop`

**Interaction:** `Interact`

**Navigation:** `CancelDash` · `Dash` · `Driver` · `Facing` · `FollowStart/Stop` · `Jump` · `MoveDirection` · `MoveStop` · `MoveTo` · `Teleport` · `SetDashes`

**Player:** `ChangePlayer` · `Player`

**Properties:** `Kill` · `Revive` · `AngularSpeed` · `Axonometry` · `CanJump` · `Collision` · `Gravity` · `Height` · `IsControllable` · `JumpForce` · `MannequinPosition/Rotation/Scale` · `Mass` · `MoveSpeed` · `Radius` · `TerminalVelocity` · `TimeMode` · `ResetVerticalVelocity`

**Ragdoll:** `RecoverRagdoll` · `StartRagdoll`

**Visuals:** `AttachProp` · `ChangeModel` · `DropProp` · `PutOnSkinMesh` · `RemoveProp` · `TakeOffSkinMesh`

### Common — `Instructions/Collection/Common/`

**Animations:** BlendShape · ChangeFloat/Integer · Layer · PlayAnimation · SetAnimation · SetBoolean · SetTrigger

**Application:** CursorLock · OpenWeb · Quit · CursorTexture · CursorVisibility

**Audio:** ~22 instructions — Play/Stop for each channel (Ambient, Music, SFX, Speech, UI), Mixer Parameter, Snapshot, Source Pitch/Volume, Volume sliders, SetAudioClip

**Debug:** Beep · Comment · ConsoleClear/Toggle · Number · Pause · Text · GizmosLine · Step

**GameObjects:** ~18 instructions — AddComponent · Destroy · Disable/Enable Collider/Component/Renderer · Instantiate · Layer · Name · PoolDestroy/Prewarm · RemoveComponent · SetActive · SetGameObject · Tag · ToggleActive

**Input:** ActionAsset Enable/Disable · MapAsset Enable/Disable · TouchstickVisibility Left/Right

**Lights:** ChangeColor · ChangeIntensity

**Logic:** BroadcastMessage · CallMethod · CheckConditions · HotspotsActive · RaiseSignal · RestartInstructions · RunActions/Conditions/Trigger · StopActions/Conditions/Trigger

**Math — Arithmetic (14):** Absolute · Add · Clamp · Cosine · Divide · Increment · Modulus · Multiply · Set · Sign · Sine · Subtract · Tangent

**Math — Boolean (6):** AND · NAND · NOR · OR · SetBool · Toggle

**Math — Geometry (24):** Add Directions/Points · Clamp · Cross/Dot Product · Distance · Normalize · ProjectPlane · ReflectPlane · RemapCoordinates · ScaleProduct · Set Direction/Point/VectorX/Y/Z · Transform/InverseTransform · UniformScale · Subtract Directions/Points

**Math — Shading (4):** LerpColor · LerpLight · LerpSaturation · SetColor

**Math — Text (4):** Join · Replace · SetString · Substring

**Physics2D (10):** AddForce · ChangeMass/Velocity · Explosion · GravityScale · IsKinematic · OverlapBox/Circle · TraceLine

**Physics3D (10):** AddForce · ChangeMass/Velocity · Explosion · IsKinematic · OverlapBox/Sphere · SetUseGravity · TraceLine

**Renderers:** ChangeMaterial · ChangeMaterialColor/Float/Texture · SetSprite

**Scenes:** Load · Unload

**Storage:** Delete · Load · LoadLatest · Reset · Save

**Time:** Frame · Scale · Wait

**Transforms:** ChangePosition/Rotation/Scale · ClearParent · LookAt · SetParent

### Testing — `Instructions/Collection/Testing/`

`InstructionTester`

### UI — `Instructions/Collection/UI/`

CanvasGroup Alpha/BlockRaycasts/Interactable · ChangeDropdown/GraphicColor/Image/InputField/RectHeight/Width/Slider/Text/TextSize/Toggle · Focus · Submit · Unfocus

### Variables — `Instructions/Collection/Variables/`

ChangeId · Clear · CollectCharacters/Markers · Filter · Iterator Next/Previous/Random · Loop · Move · Remove · Reverse · Shuffle · SortAlphabetically/SortDistance · Swap

---

## Common Pattern: `TInstructionShot*`

Most shot-specific instructions follow a template pattern:

```
TInstructionShot (abstract base)
├── TInstructionShotAnchor
├── TInstructionShotAnimation
├── TInstructionShotFirstPerson
├── TInstructionShotFollow
├── TInstructionShotHeadBobbing
├── TInstructionShotHeadLeaning
├── TInstructionShotLockOn
├── TInstructionShotLook
├── TInstructionShotNoise
├── TInstructionShotPeek
├── TInstructionShotThirdPerson
├── TInstructionShotTrack
└── TInstructionShotZoom
```

Each provides `Set/Get` for the shot system's parameter and sends a signal (`ShotSystem.EventChange`) when modified.
