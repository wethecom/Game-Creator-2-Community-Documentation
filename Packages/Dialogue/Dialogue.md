# Dialogue API Reference

**Namespace:** `GameCreator.Runtime.Dialogue`  
**UI Sub-namespace:** `GameCreator.Runtime.Dialogue.UnityUI`  
**Assembly:** `GameCreator.Runtime.Dialogue`  
**Repository ID:** `dialogue.general`

---

## Architecture Overview

The Dialogue package provides a branching-node conversation system. A `Dialogue` component holds a `Story` asset. During playback, the `Story` traverses a tree of `Node` objects. Each `Node` has a `TNodeType` (Text/Choice/Random) that controls flow, an optional `Actor` for the speaker, text content, animation, audio, and Visual Scripting hooks. A `DialogueSkin` prefab is instantiated to render the UI; `SpeechSkin` prefabs handle per-speaker speech bubbles. The `DialogueUI` orchestrates child `TDialogueUnitUI` components (speech, choices, portraits, logs, timer, coordinates). Global settings are stored in a `DialogueRepository`.

---

## 1. Dialogue Component

The root MonoBehaviour that runs a conversation.

| Type | File | Description |
|------|------|-------------|
| `Dialogue` | `Components\Dialogue.cs` | Main component. Call `Play(Args)` to start, `Stop()` to cancel. |

### Static Properties
| Property | Type | Description |
|----------|------|-------------|
| `Current` | `Dialogue` | The currently playing Dialogue instance (or null). |
| `CurrentActor` | `Actor` | The Actor of the current node. |
| `PreviousActor` | `Actor` | The Actor of the previous node. |

### Instance Properties
| Property | Type | Description |
|----------|------|-------------|
| `Story` | `Story` | The Story asset containing content and visit state. |

### Static Events
| Event | Signature | Description |
|-------|-----------|-------------|
| `EventAnyStart` | `Action<Dialogue>` | Fired when any Dialogue starts playing. |
| `EventAnyFinish` | `Action<Dialogue>` | Fired when any Dialogue finishes. |
| `EventStartLine` | `Action<Dialogue>` | Fired when any Dialogue starts a new line. |
| `EventFinishLine` | `Action<Dialogue>` | Fired when any Dialogue finishes a line. |

### Instance Events
| Event | Signature | Description |
|-------|-----------|-------------|
| `EventStart` | `Action` | Fired when this Dialogue starts. |
| `EventFinish` | `Action` | Fired when this Dialogue finishes. |
| `EventStartNext` | `Action<int>` | Fired when a new node starts (node ID). |
| `EventFinishNext` | `Action<int>` | Fired when a node finishes (node ID). |

### Public Methods
| Method | Signature | Description |
|--------|-----------|-------------|
| `Play` | `async Task Play(Args args)` | Plays or resumes the story. Stops any currently playing dialogue first. |
| `Stop` | `void Stop()` | Cancels the story playback. |

---

## 2. Story & Content Model

The data layer that defines and runs a dialogue tree.

| Type | File | Description |
|------|------|-------------|
| `Story` | `Dialogue\Story.cs` | Serializable story state; runs the node tree via `Play(Args)`. |
| `Content` | `Dialogue\Story\Content.cs` | Tree of `Node` objects with `DialogueSkin`, roles, and time mode. |
| `Node` | `Dialogue\Nodes\Node.cs` | A single node in the dialogue tree (text, actor, animation, conditions, etc.). |
| `Role` | `Dialogue\Story\Role.cs` | Maps an `Actor` to a scene target `GameObject`. |
| `Tag` | `Dialogue\Story\Tag.cs` | Struct linking an `IdString` tag name to a node ID. |
| `Visits` | `Dialogue\Story\Visits.cs` | Tracks visited nodes/tags and overall visited state. |
| `VisitsNodes` | `Dialogue\Visits\VisitsNodes.cs` | `TSerializableHashSet<int>` of visited node IDs. |
| `VisitsTags` | `Dialogue\Visits\VisitsTags.cs` | `TSerializableHashSet<IdString>` of visited tag names. |

### Story

| Member | Signature | Description |
|--------|-----------|-------------|
| `Content` | `Content` | The node tree content. |
| `Visits` | `Visits` | Visit tracking state. |
| `Time` | `TimeMode` | Time mode from Content (get/set). |
| `IsCanceled` | `bool` | True if playback should halt. |
| `EventStartNext` | `event Action<int>` | Fired before a node runs. |
| `EventFinishNext` | `event Action<int>` | Fired after a node finishes. |
| `Play` | `async Task Play(Args args)` | Traverses the node tree from root nodes. |
| `Continue` | `void Continue()` | Signals the current node to continue (for `UntilInteraction` duration). |

### Content

Extends `TSerializableTree<Node>`, implements `ISerializationCallbackReceiver`.

| Member | Signature | Description |
|--------|-----------|-------------|
| `DialogueSkin` | `DialogueSkin` | The skin used to render this dialogue. |
| `Time` | `TimeMode` | Time update mode (scaled/unscaled). |
| `FindByTag` | `int FindByTag(IdString tag)` | Returns node ID matching a tag, or `NODE_INVALID`. |
| `GetTags` | `List<Tag> GetTags()` | Returns all tags assigned to nodes. |
| `GetTargetFromActor` | `GameObject GetTargetFromActor(Actor, Args)` | Returns the scene GameObject for an actor. |

### Node

| Member | Signature | Description |
|--------|-----------|-------------|
| `NodeType` | `TNodeType` (get/set) | The type behavior (Text/Choice/Random). |
| `Text` | `string` | The resolved text content. |
| `Actor` | `Actor` | The speaking actor. |
| `Expression` | `int` | Index of the actor's expression. |
| `Portrait` | `PortraitMode` | Which portrait slot to use. |
| `Animation` | `AnimationClip` | Optional animation clip. |
| `Duration` | `NodeDuration` | How long the node waits before proceeding. |
| `Tag` | `IdString` | Optional tag for jump targets. |
| `Jump` | `NodeJump` | Jump behavior (continue/exit/jump-to-tag). |
| `Run` | `async Task<NodeJump> Run(int id, Story, Args)` | Executes the node (text display, audio, animation, type). |
| `GetNext` | `List<int> GetNext(int id, Story, Args)` | Returns child node IDs based on node type. |
| `CanRun` | `bool CanRun(Args args)` | Checks conditions. |
| `Continue` | `void Continue()` | Signals to continue (for interaction-based duration). |

**Events on Node:** `EventStart`, `EventStartOnStart`, `EventFinishOnStart`, `EventStartText`, `EventFinishText`, `EventStartType`, `EventFinishType`, `EventStartOnFinish`, `EventFinishOnFinish`, `EventFinish`, `EventStartChoice`, `EventFinishChoice`.

### Role

| Member | Signature | Description |
|--------|-----------|-------------|
| `Actor` | `Actor` | The actor. |
| `Target` | `PropertyGetGameObject` | Property for the actor's scene GameObject. |

### Tag (struct)

| Member | Signature | Description |
|--------|-----------|-------------|
| `Name` | `IdString` | Tag identifier. |
| `NodeId` | `int` | The node this tag belongs to. |

### Visits

| Member | Signature | Description |
|--------|-----------|-------------|
| `Nodes` | `VisitsNodes` | Set of visited node IDs. |
| `Tags` | `VisitsTags` | Set of visited tag names. |
| `IsVisited` | `bool` (get/set) | Whether the story has been visited at all. |
| `Clear` | `void Clear()` | Clears all visited data. |
| `RemoveNode` | `bool RemoveNode(int nodeId)` | Removes a node from visited set. |
| `RemoveTag` | `bool RemoveTag(IdString tag)` | Removes a tag from visited set. |

---

## 3. Node Types

Plugable node behaviors controlling dialogue flow.

| Type | File | Description |
|------|------|-------------|
| `TNodeType` | `Dialogue\Nodes\TNodeType.cs` | Abstract base for all node types. |
| `NodeTypeText` | `Dialogue\Nodes\NodeTypeText.cs` | Simple text node; proceeds to children. |
| `NodeTypeChoice` | `Dialogue\Nodes\NodeTypeChoice.cs` | Player picks one child option. |
| `NodeTypeRandom` | `Dialogue\Nodes\NodeTypeRandom.cs` | Picks a random child. |

### TNodeType (abstract)

| Member | Signature | Description |
|--------|-----------|-------------|
| `IsBranch` | `abstract bool` | Whether this type produces branches. |
| `Run` | `abstract Task Run(int id, Story, Args)` | Executes the node type logic. |
| `GetNext` | `abstract List<int> GetNext(int id, Story, Args)` | Returns next node IDs. |
| `EventStartChoice` | `event Action<int>` | Fired when choice starts. |
| `EventFinishChoice` | `event Action<int>` | Fired when choice ends. |

### NodeTypeText

| Member | Signature | Description |
|--------|-----------|-------------|
| `IsBranch` | `false` | Text nodes are not branch nodes. |
| `Run` | `Task.CompletedTask` | No additional logic; text is handled by Node. |
| `GetNext` | `List<int>` | Returns `story.Content.Children(id)`. |

### NodeTypeChoice

| Member | Signature | Description |
|--------|-----------|-------------|
| `IsBranch` | `true` | Choice nodes are branch nodes. |
| `CurrentDuration` | `float` | Total duration for timed choice. |
| `CurrentElapsed` | `float` | Elapsed time for timed choice. |
| `GetHideUnavailable` | `bool GetHideUnavailable(DialogueSkin)` | Whether to hide choices that fail conditions. |
| `GetHideVisited` | `bool GetHideVisited(DialogueSkin)` | Whether to hide already-chosen options. |
| `GetShuffleChoices` | `bool GetShuffleChoices(DialogueSkin)` | Whether to randomize order. |
| `GetTimedChoice` | `bool GetTimedChoice(DialogueSkin)` | Whether there is a time limit. |
| `GetTimeout` | `TimeoutBehavior GetTimeout(DialogueSkin)` | Behavior when timer expires. |
| `GetDuration` | `float GetDuration(DialogueSkin, Args)` | Duration of the timed choice. |
| `GetChoices` | `List<int> GetChoices(Story, int nodeId, Args, bool removeUnavailable)` | Returns filtered choice node IDs. |
| `Choose` | `void Choose(int nodeId)` | Selects a choice by node ID. |
| `Run` | `async Task Run(int id, Story, Args)` | Waits for player choice or timeout. |
| `GetNext` | `List<int> GetNext(int id, Story, Args)` | Returns the chosen node's children. |

### NodeTypeRandom

| Member | Signature | Description |
|--------|-----------|-------------|
| `IsBranch` | `true` | Random nodes are branch nodes. |
| `Run` | `Task.CompletedTask` | No additional runtime logic. |
| `GetNext` | `List<int> GetNext(int id, Story, Args)` | Returns one random child that passes `CanRun`. |

---

## 4. Node Data Classes

Supporting types used by `Node`.

| Type | File | Description |
|------|------|-------------|
| `NodeText` | `Dialogue\Nodes\NodeText.cs` | Rich text content with inline value slots. |
| `NodeText.NodeTextValue` | `Dialogue\Nodes\NodeText.cs` | A single replaceable value in text. |
| `NodeAnimation` | `Dialogue\Nodes\NodeAnimation.cs` | Animation settings (avatar mask, blend mode, transitions). |
| `NodeJump` | `Dialogue\Nodes\NodeJump.cs` (struct) | Jump instruction (Continue/Exit/JumpTo). |
| `NodeSequence` | `Dialogue\Nodes\NodeSequence.cs` | Sequence timeline for animation tracks. |
| `TimedChoice` | `Dialogue\Nodes\TimedChoice.cs` | Settings for timed choices. |
| `Acting` | `Dialogue\Classes\Acting.cs` | Actor assignment with portrait mode and expression index. |
| `Expressing` | `Dialogue\Classes\Expressing.cs` | Actor + expression index for property getters. |

### NodeText

Extends `TPolymorphicList<NodeTextValue>`.

| Member | Signature | Description |
|--------|-----------|-------------|
| `Value` | `string` | The resolved text after Init(). |
| `Length` | `int` | Number of inline values. |
| `Init` | `void Init(Args args)` | Resolves text with values and global dialogue values. |
| `Get` | `string Get(Args args)` | Returns text with `{0}`..`{n}` replacements and `{key}` global values. |

**NodeTextValue** sub-type:
| Member | Signature | Description |
|--------|-----------|-------------|
| `InBold` | `bool` | Whether text is bold. |
| `InItalic` | `bool` | Whether text is italic. |
| `UseColor` | `bool` | Whether to apply a custom color. |
| `GetText` | `string GetText(Args args)` | Returns the value string. |
| `GetColor` | `Color GetColor(Args args)` | Returns the color. |

### NodeAnimation

| Member | Signature | Description |
|--------|-----------|-------------|
| `AvatarMask` | `AvatarMask` | Avatar mask for animation. |
| `BlendMode` | `BlendMode` | Animation blend mode. |
| `Delay` | `float` | Delay before animation. |
| `Speed` | `float` | Animation speed. |
| `UseRootMotion` | `bool` | Whether to use root motion. |
| `TransitionIn` | `float` | Transition-in duration. |
| `TransitionOut` | `float` | Transition-out duration. |

### NodeJump (struct)

| Member | Signature | Description |
|--------|-----------|-------------|
| `Jump` | `JumpType` | Type of jump. |
| `JumpTo` | `IdString` | Target tag (when Jump is `Jump`). |
| `Continue` | `static NodeJump Continue()` | Factory: continue to children. |
| `Exit` | `static NodeJump Exit()` | Factory: exit dialogue. |
| `To` | `static NodeJump To(IdString tag)` | Factory: jump to tag. |

### TimedChoice

| Member | Signature | Description |
|--------|-----------|-------------|
| `IsTimed` | `bool` | Whether the choice is timed. |
| `Timeout` | `TimeoutBehavior` | Behavior on timeout. |
| `GetDuration` | `float GetDuration(Args args)` | Duration of the timer. |

### Acting

| Member | Signature | Description |
|--------|-----------|-------------|
| `Portrait` | `PortraitMode` | Which portrait slot to use. |
| `Actor` | `Actor` | The assigned actor. |
| `Expression` | `int` | Expression index on the actor. |

### Expressing

| Member | Signature | Description |
|--------|-----------|-------------|
| `Actor` | `Actor` | The actor. |
| `Expression` | `int` | Expression index. |
| `GetSprite` | `Sprite GetSprite(Args args)` | Returns the expression sprite. |

---

## 5. Enums

| Enum | File | Values |
|------|------|--------|
| `JumpType` | `Dialogue\Enums\JumpType.cs` | `Continue`, `Exit`, `Jump` |
| `NodeDuration` | `Dialogue\Enums\NodeDuration.cs` | `UntilInteraction`, `Timeout`, `Audio`, `Animation` |
| `NodeTypeData` | `Dialogue\Enums\NodeTypeData.cs` | `FromSkin`, `FromNode` |
| `Portrait` | `Dialogue\Enums\Portrait.cs` | `None`, `Primary`, `Alternate` |
| `PortraitMode` | `Dialogue\Enums\PortraitMode.cs` | `None`, `Primary`, `Alternate`, `ActorDefault` |
| `TimeoutBehavior` | `Dialogue\Enums\TimeoutBehavior.cs` | `ChooseRandom`, `ChooseFirst`, `ChooseLast` |

---

## 6. Skin-Level Defaults

Default values stored in `DialogueSkin` that individual nodes can override via `NodeTypeData`.

| Type | File | Description |
|------|------|-------------|
| `ValuesNodeChoices` | `Dialogue\Classes\ValuesNodeChoices.cs` | Default choice behavior for a skin. |
| `ValuesNodeRandom` | `Dialogue\Classes\ValuesNodeRandom.cs` | Default random behavior for a skin. |

### ValuesNodeChoices

| Member | Signature | Description |
|--------|-----------|-------------|
| `HideUnavailable` | `bool` | Hide choices with failing conditions. |
| `HideVisited` | `bool` | Hide already-chosen options. |
| `SkipChoice` | `bool` | Automatically skip to choice content. |
| `ShuffleChoices` | `bool` | Randomize choice order. |
| `TimedChoice` | `TimedChoice` | Default timed-choice settings. |
| `AutoOneChoice` | `bool` | Auto-select when only one choice is available. |

### ValuesNodeRandom

| Member | Signature | Description |
|--------|-----------|-------------|
| `AllowRepeat` | `bool` | Whether the same random child can be picked consecutively. |

---

## 7. Actors & Expressions

| Type | File | Description |
|------|------|-------------|
| `Actor` | `ScriptableObjects\Actor.cs` | ScriptableObject defining a speaker. |
| `Actant` | `Actors\Actant.cs` | Name/description data for an actor. |
| `Expressions` | `Actors\Expressions.cs` | Polymorphic list of `Expression`. |
| `Expression` | `Actors\Expression.cs` | A named expression with sprite, speech skin override, and Visual Scripting hooks. |
| `IExpression` | `Actors\IExpression.cs` | Interface for expression lifecycle (`OnStart`, `OnEnd`). |
| `Typewriter` | `Actors\Typewriter.cs` | Typewriter effect settings (speed, gibberish audio, pitch). |

### Actor

| Member | Signature | Description |
|--------|-----------|-------------|
| `ExpressionsLength` | `int` | Number of expressions. |
| `Typewriter` | `Typewriter` | Typewriter settings. |
| `OverrideSpeechSkin` | `SpeechSkin` | Optional per-actor speech skin. |
| `Portrait` | `Portrait` | Default portrait slot. |
| `GetName` | `string GetName(Args args)` | Resolved name. |
| `GetDescription` | `string GetDescription(Args args)` | Resolved description. |
| `GetExpressionFromId` | `Expression GetExpressionFromId(IdString)` | Lookup expression by ID. |
| `GetExpressionFromIndex` | `Expression GetExpressionFromIndex(int)` | Lookup expression by index. |

Constants: `COMMAND_ACTOR_START = "on-dialogue-actor-start"`, `COMMAND_ACTOR_FINISH = "on-dialogue-actor-finish"`.

### Expression

Implements `IExpression`.

| Member | Signature | Description |
|--------|-----------|-------------|
| `Id` | `IdString` | Unique expression identifier. |
| `OverrideSpeechSkin` | `SpeechSkin` | Optional per-expression speech skin. |
| `GetSprite` | `Sprite GetSprite(Args args)` | Expression portrait sprite. |
| `OnStart` | `async Task OnStart(Args args)` | Runs the On-Start instructions. |
| `OnEnd` | `async Task OnEnd(Args args)` | Runs the On-End instructions. |

### Typewriter

| Member | Signature | Description |
|--------|-----------|-------------|
| `Pitch` | `Vector2` | Gibberish audio pitch range. |
| `GetDuration` | `float GetDuration(string text)` | Typewriter duration in seconds. |
| `GetCharactersVisible` | `int GetCharactersVisible(float startTime, TimeMode)` | Number of characters that should be visible at a given time. |
| `GetGibberish` | `AudioClip GetGibberish(Args args)` | Gibberish audio clip. |
| `StripTags` | `static string StripTags(string)` | Strips HTML-style tags from text. |

---

## 8. UI Framework

| Type | File | Namespace | Description |
|------|------|-----------|-------------|
| `DialogueUI` | `UI\DialogueUI.cs` | `UnityUI` | Root UI controller; manages skin lifecycle and dispatches to child units. |
| `TDialogueUnitUI` | `UI\TDialogueUnitUI.cs` | `UnityUI` | Abstract base for UI sub-components. |
| `SpeechUI` | `UI\SpeechUI.cs` | `UnityUI` | Speech bubble UI. |

### DialogueUI

| Member | Signature | Description |
|--------|-----------|-------------|
| `Current` | `static DialogueUI` | Currently active UI instance. |
| `IsOpen` | `static bool` | Whether dialogue UI is open. |
| `DialogueSkin` | `DialogueSkin` | The active dialogue skin. |
| `SpeechSkin` | `SpeechSkin` | The active speech skin. |
| `EventStart` | `static event Action` | Fired when UI opens. |
| `EventFinish` | `static event Action` | Fired when UI closes. |
| `EventOnStartNext` | `event Action<Story, int, Args>` | Fired when a new node starts. |
| `EventOnFinishNext` | `event Action<Story, int, Args>` | Fired when a node finishes. |
| `Open` | `static async Task Open(DialogueSkin, Dialogue, bool isNew)` | Instantiates and opens the UI. |

### TDialogueUnitUI (abstract)

| Member | Signature | Description |
|--------|-----------|-------------|
| `OnAwake` | `virtual void OnAwake(DialogueUI)` | Initialization. |
| `OnReset` | `abstract void OnReset(bool isNew)` | Reset state. |
| `OnStartNext` | `abstract void OnStartNext(Story, int nodeId, Args)` | Called when a new node starts. |
| `OnFinishNext` | `abstract void OnFinishNext(Story, int nodeId, Args)` | Called when a node finishes. |

### SpeechUI

| Member | Signature | Description |
|--------|-----------|-------------|
| `Current` | `static SpeechUI` | Currently active speech UI. |
| `Skip` | `void Skip()` | Skips typewriter animation or advances to next line. |

---

## 9. UI Components

| Type | File | Namespace | Description |
|------|------|-----------|-------------|
| `DialogueChoiceUI` | `UI\DialogueChoiceUI.cs` | `UnityUI` | Individual choice button. |
| `DialogueUnitChoicesUI` | `UI\DialogueUnitChoicesUI.cs` | `UnityUI` | Choices container unit. |
| `DialogueUnitLogsUI` | `UI\DialogueUnitLogsUI.cs` | `UnityUI` | Scrollable log of past lines. |
| `DialogueUnitPortraitsUI` | `UI\DialogueUnitPortraitsUI.cs` | `UnityUI` | Primary/alternate portrait display. |
| `DialogueUnitTimerUI` | `UI\DialogueUnitTimerUI.cs` | `UnityUI` | Timed-choice countdown bar. |
| `DialogueLogUI` | `UI\DialogueLogUI.cs` | `UnityUI` | Single log entry. |
| `DialogueCoordinatesUI` | `UI\DialogueCoordinatesUI.cs` | `UnityUI` | Positions UI relative to an actor or game object. |

### DialogueChoiceUI

| Member | Signature | Description |
|--------|-----------|-------------|
| `Button` | `Button` | The UI Button component. |
| `EventChoice` | `static event Action<int>` | Static event for selecting by index. |
| `Setup` | `void Setup(int index, int nodeId, Node, Story, Args, DialogueUnitChoicesUI)` | Configures choice appearance and callbacks. |
| `SelectIndex` | `static void SelectIndex(int index)` | Programmatically selects a choice by 1-based index. |

### DialogueUnitChoicesUI

| Member | Signature | Description |
|--------|-----------|-------------|
| `Choose` | `void Choose(int choiceId)` | Makes a choice by node ID. |
| `Select` | `void Select()` | Plays the select audio clip. |

### DialogueUnitLogsUI

| Member | Signature | Description |
|--------|-----------|-------------|
| `Clear` | `void Clear()` | Clears all log entries. |

### DialogueLogUI

| Member | Signature | Description |
|--------|-----------|-------------|
| `Setup` | `void Setup(Node, Args)` | Fills text, name, description, and portrait. |

### DialogueUnitTimerUI

No public methods beyond `TDialogueUnitUI` overrides. Displays a countdown bar for timed choices.

### DialogueUnitPortraitsUI

No public methods beyond `TDialogueUnitUI` overrides. Manages primary and alternate portrait slots with speaker/listener tinting.

### DialogueCoordinatesUI

Positions the dialogue UI relative to a target. Anchors to either the speaking actor or a specified GameObject.

---

## 10. Skin System

| Type | File | Description |
|------|------|-------------|
| `DialogueSkin` | `ScriptableObjects\DialogueSkin.cs` | TSkin\<GameObject\> for the dialogue window. |
| `SpeechSkin` | `ScriptableObjects\SpeechSkin.cs` | TSkin\<GameObject\> for speech bubbles. |

### DialogueSkin

| Member | Signature | Description |
|--------|-----------|-------------|
| `Controller` | `RuntimeAnimatorController` | Animator override controller. |
| `DurationOpen` | `float` | Open animation length. |
| `DurationClose` | `float` | Close animation length. |
| `ValuesChoices` | `ValuesNodeChoices` | Default choice settings. |
| `ValuesRandom` | `ValuesNodeRandom` | Default random settings. |
| `RequireSkin` | `DialogueUI RequireSkin()` | Instantiates and returns the DialogueUI prefab. |
| `PlayClipStart` | `void PlayClipStart()` | Plays the start audio clip. |
| `PlayClipFinish` | `void PlayClipFinish()` | Plays the finish audio clip. |
| `PlayClipSelect` | `void PlayClipSelect()` | Plays the select audio clip. |
| `PlayClipSubmit` | `void PlayClipSubmit()` | Plays the submit audio clip. |

### SpeechSkin

| Enum `AnimationWhen` | Values |
|----------------------|--------|
| | `NewSpeaker`, `Always` |

| Member | Signature | Description |
|--------|-----------|-------------|
| `Controller` | `RuntimeAnimatorController` | Animator override controller. |
| `AnimateWhen` | `AnimationWhen` | When to play the open animation. |
| `OverrideLog` | `GameObject` | Optional alternate log prefab. |
| `PlayClipStart` | `void PlayClipStart()` | Plays the start audio clip. |
| `PlayClipFinish` | `void PlayClipFinish()` | Plays the finish audio clip. |

---

## 11. Settings & Repository

| Type | File | Description |
|------|------|-------------|
| `DialogueRepository` | `Settings\DialogueRepository.cs` | Repository holding global dialogue values. |
| `DialogueSettings` | `Settings\DialogueSettings.cs` | Asset repository registration. |
| `Values` | `Settings\Classes\Values.cs` | Polymorphic list of `Value`. |
| `Value` | `Settings\Classes\Value.cs` | A single global text value with formatting. |

### DialogueRepository

| Member | Signature | Description |
|--------|-----------|-------------|
| `Values` | `Values` | Global values accessible via `{key}` in node text. |

### Values

| Member | Signature | Description |
|--------|-----------|-------------|
| `Length` | `int` | Number of values. |
| `Get` | `Value[]` | Array of values. |

### Value

| Member | Signature | Description |
|--------|-----------|-------------|
| `Key` | `string` | The key string (used as `{key}` in text). |
| `InBold` | `bool` | Whether text is bold. |
| `InItalic` | `bool` | Whether text is italic. |
| `UseColor` | `bool` | Whether to apply custom color. |
| `GetText` | `string GetText(Args args)` | Resolved value text. |
| `GetColor` | `Color GetColor(Args args)` | Resolved color. |

---

## 12. Memories

| Type | File | Description |
|------|------|-------------|
| `MemoryDialogue` | `Memories\MemoryDialogue.cs` | Memory that persists visited node/tag state. |
| `TokenDialogue` | `Memories\Tokens\TokenDialogue.cs` | Serialization token for dialogue visit state. |

### MemoryDialogue

| Member | Signature | Description |
|--------|-----------|-------------|
| `GetToken` | `Token GetToken(GameObject target)` | Creates a token from the Dialogue component. |
| `OnRemember` | `void OnRemember(GameObject, Token)` | Restores visited state from a token. |

### TokenDialogue

| Member | Signature | Description |
|--------|-----------|-------------|
| `OnRemember` | `static void OnRemember(Dialogue, Token)` | Restores visit state on a Dialogue. |

---

## 13. Shots (Camera)

| Type | File | Description |
|------|------|-------------|
| `ShotTypeMultipleShots` | `Shots\ShotTypeMultipleShots.cs` | Shot type that switches between multiple camera shots. |
| `ShotCameraEntry` | `Shots\Classes\ShotCameraEntry.cs` | Single shot entry. |
| `ShotCameraList` | `Shots\Classes\ShotCameraList.cs` | Array of shot entries. |
| `ShotSystemSwitcher` | `Shots\Systems\ShotSystemSwitcher.cs` | Shot system for automatic camera switching. |

### ShotTypeMultipleShots

| Member | Signature | Description |
|--------|-----------|-------------|
| `Args` | `Args` (override) | Delegates to current shot. |
| `Ignore` | `Transform[]` (override) | Delegates to current shot. |
| `UseSmoothPosition` | `bool` (override) | Delegates to current shot. |
| `UseSmoothRotation` | `bool` (override) | Delegates to current shot. |
| `HasTarget` | `bool` (override) | Whether current shot exists. |
| `Target` | `Vector3` (override) | Delegates to current shot. |

### ShotSystemSwitcher

| Member | Signature | Description |
|--------|-----------|-------------|
| `Id` | `int` | System ID. |
| `CurrentShot` | `ShotCamera` | Currently active camera shot. |

---

## 14. Property Types

Custom `PropertyTypeGet*` implementations for the Dialogue package.

### String Properties

| Type | File | Category | Description |
|------|------|----------|-------------|
| `GetStringActorName` | `Properties\Get\String\GetStringActorName.cs` | Dialogue/Actor Name | Name of a specific Actor asset. |
| `GetStringActorDescription` | `Properties\Get\String\GetStringActorDescription.cs` | Dialogue/Actor Description | Description of a specific Actor asset. |
| `GetStringCurrentActorName` | `Properties\Get\String\GetStringCurrentActorName.cs` | Dialogue/Current Actor Name | Name of the currently speaking actor. |
| `GetStringCurrentActorDescription` | `Properties\Get\String\GetStringCurrentActorDescription.cs` | Dialogue/Current Actor Description | Description of the currently speaking actor. |
| `GetStringPreviousActorName` | `Properties\Get\String\GetStringPreviousActorName.cs` | Dialogue/Previous Actor Name | Name of the previously speaking actor. |
| `GetStringPreviousActorDescription` | `Properties\Get\String\GetStringPreviousActorDescription.cs` | Dialogue/Previous Actor Description | Description of the previously speaking actor. |

### GameObject Properties

| Type | File | Namespace | Category | Description |
|------|------|-----------|----------|-------------|
| `GetGameObjectDialogue` | `Properties\Get\GameObject\GetGameObjectDialogue.cs` | `Dialogue` | Dialogue/Dialogue | Reference to a Dialogue component's GameObject. |
| `GetGameObjectDialoguePlaying` | `Properties\Get\GameObject\GetGameObjectDialoguePlaying.cs` | `Dialogue` | Dialogue/Dialogue Playing | Currently playing Dialogue's GameObject. |
| `GetGameObjectDialogueUICurrent` | `Properties\Get\GameObject\UI\GetGameObjectDialogueUICurrent.cs` | `Dialogue.UnityUI` | Dialogue/UI/Current Dialogue UI | Current DialogueUI's GameObject. |
| `GetGameObjectSpeechUICurrent` | `Properties\Get\GameObject\UI\GetGameObjectSpeechUICurrent.cs` | `Dialogue.UnityUI` | Dialogue/UI/Current Speech UI | Current SpeechUI's GameObject. |

### Sprite Properties

| Type | File | Category | Description |
|------|------|----------|-------------|
| `GetSpriteDialogueActorExpression` | `Properties\Get\Sprites\GetSpriteDialogueActorExpression.cs` | Dialogue/Actor Expression | Expression sprite from an actor. |

### Audio Properties

| Type | File | Category | Description |
|------|------|----------|-------------|
| `GetAudioGibberishDefault` | `Properties\Get\Audio\GetAudioGibberishDefault.cs` | Dialogue/Gibberish | Procedurally generated gibberish audio clip. |

---

## 15. Visual Scripting — Conditions

| Type | File | Category | Description |
|------|------|----------|-------------|
| `ConditionDialogueHasPlayed` | `VisualScripting\Conditions\ConditionDialogueHasPlayed.cs` | Dialogue/Dialogue Played | True if the Dialogue component has been played. |
| `ConditionDialogueTagVisited` | `VisualScripting\Conditions\ConditionDialogueTagVisited.cs` | Dialogue/Tag Visited | True if a specific tag has been visited. |

---

## 16. Visual Scripting — Events

| Type | File | Category | Description |
|------|------|----------|-------------|
| `EventDialogueOnStart` | `VisualScripting\Events\EventDialogueOnStart.cs` | Dialogue/On Start Dialogue | A specific Dialogue starts playing. |
| `EventDialogueOnFinish` | `VisualScripting\Events\EventDialogueOnFinish.cs` | Dialogue/On Finish Dialogue | A specific Dialogue finishes playing. |
| `EventDialogueOnAnyStart` | `VisualScripting\Events\EventDialogueOnAnyStart.cs` | Dialogue/On Start Any Dialogue | Any Dialogue starts playing. |
| `EventDialogueOnAnyFinish` | `VisualScripting\Events\EventDialogueOnAnyFinish.cs` | Dialogue/On Finish Any Dialogue | Any Dialogue finishes playing. |
| `EventDialogueStartLine` | `VisualScripting\Events\EventDialogueStartLine.cs` | Dialogue/On Start Dialogue Line | A Dialogue starts a new line (specific or any). |
| `EventDialogueFinishLine` | `VisualScripting\Events\EventDialogueFinishLine.cs` | Dialogue/On Finish Dialogue Line | A Dialogue finishes a line (specific or any). |
| `EventDialogueActorStartsLine` | `VisualScripting\Events\EventDialogueActorStartsLine.cs` | Dialogue/On Actor Start Line | The actor's target receives the start command. |
| `EventDialogueActorFinishLine` | `VisualScripting\Events\EventDialogueActorFinishLine.cs` | Dialogue/On Actor Finish Line | The actor's target receives the finish command. |

---

## 17. Visual Scripting — Instructions

| Type | File | Namespace | Category | Description |
|------|------|-----------|----------|-------------|
| `InstructionDialoguePlay` | `VisualScripting\Instructions\InstructionDialoguePlay.cs` | `Dialogue` | Dialogue/Play Dialogue | Plays a Dialogue component. |
| `InstructionDialogueStop` | `VisualScripting\Instructions\InstructionDialogueStop.cs` | `Dialogue` | Dialogue/Stop Dialogue | Stops a Dialogue component. |
| `InstructionDialogueUIChoiceIndex` | `VisualScripting\Instructions\UI\InstructionDialogueUIChoiceIndex.cs` | `Dialogue.UnityUI` | Dialogue/UI/Choice Index | Selects a choice by 1-based index. |
| `InstructionDialogueUISkip` | `VisualScripting\Instructions\UI\InstructionDialogueUISkip.cs` | `Dialogue.UnityUI` | Dialogue/UI/Skip Line | Skips the current line via a SpeechUI. |

---

## 18. Icons

Editor-only icon assets (no runtime API).

| Type | File |
|------|------|
| `IconDialogue` | `Icons\IconDialogue.cs` |
| `IconDialogueSkin` | `Icons\IconDialogueSkin.cs` |
| `IconExpression` | `Icons\IconExpression.cs` |
| `IconNodeChoice` | `Icons\IconNodeChoice.cs` |
| `IconNodeNew` | `Icons\IconNodeNew.cs` |
| `IconNodeRandom` | `Icons\IconNodeRandom.cs` |
| `IconNodeText` | `Icons\IconNodeText.cs` |
