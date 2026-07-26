# GameCreator.Runtime.Common API Reference

**Namespace:** `GameCreator.Runtime.Common` (also `Common.Audio`, `Common.Mathematics`, `Common.UnityUI`, `Common.SaveSystem`, `Runtime.Console`)

The Common namespace is the foundational layer of GameCreator. It provides cross-cutting utilities, data structures, input handling, audio, save/load, settings, pooling, spatial hashing, and more.

---

## Core Structures (`Structures/`)

### `Singleton<T>`
- **File:** `Structures/Singleton.cs`
- **Thread-safe singleton base** for MonoBehaviour-derived singletons.
- **Properties:** `bool SurviveSceneLoads`
- **Methods:** `void WakeUp()` — Ensure instance creation.

### `SpatialHash`
- **File:** `Structures/SpatialHash/SpatialHash.cs`
- **Spatial partitioning** using `NativeParallelMultiHashMap`. Efficient spatial queries.
- **Interfaces:** `ISpatialHash` — Implement on objects that can be spatially indexed.
- **Structs:** `Candidate`, `HashKey`, `Record`
- **Methods:**
  - `void Insert(ISpatialHash item)` — Add item.
  - `void Remove(ISpatialHash item)` — Remove item.
  - `void Find(Vector3 point, float radius, List<ISpatialHash> result)` — Query.

### `StateMachine`
- **File:** `Structures/StateMachine/TStateMachine.cs`
- **Generic state machine.**
- **Interfaces:** `IState`, `IStateMachine`
- **Classes:** `TStateMachine` (abstract), `TState` (abstract)
- **Events:** `EventStateEnter`, `EventStateExit`

### `TreeView`
- **File:** `Structures/TreeView/`
- **Generic tree data structures.**
- **Classes:** `TreeNode`, `TreeNodes`, `TSerializableTree`, `TTreeData`, `TTreeDataItem`

### Other Data Structures
| Class | File | Description |
|---|---|---|
| `Ring` | `Ring.cs` | Circular buffer |
| `Save` | `Save.cs` | Save metadata |
| `SaveWithUniqueID` | `SaveWithUniqueID.cs` | ID-tracked save data |
| `UniqueID` | `UniqueID.cs` | Unique identifier |
| `Trie` | `Trie.cs` | Prefix tree |
| `TSerializableDictionary` | `TSerializableDictionary.cs` | Serializable dictionary |
| `TSerializableHashSet` | `TSerializableHashSet.cs` | Serializable hash set |
| `TSerializableLinkList` | `TSerializableLinkList.cs` | Serializable linked list |
| `TSerializableMatrix2D` | `TSerializableMatrix2D.cs` | Serializable 2D matrix |

---

## Audio System (`Audio/`) — Namespace `GameCreator.Runtime.Common.Audio`

### `AudioManager : Singleton<AudioManager>, IGameSave`
- **File:** `Audio/AudioManager.cs`
- **Central audio manager.** Singleton, survives scene loads.
- **Properties:**
  - `Volume Volume` — Master volume control.
  - `SoundEffect SoundEffect` — One-shot SFX (gunshots, footsteps).
  - `Ambient Ambient` — Looped ambient sounds.
  - `Music Music` — Background music.
  - `Speech Speech` — Character speech/dialogue.
  - `UserInterface UserInterface` — UI sounds.
- **Save:** Volume settings are persisted.

### Audio Channels
| Class | File | Description |
|---|---|---|
| `IAudioChannel` | `Channels/IAudioChannel.cs` | Channel interface |
| `TAudioChannel` | `Channels/TAudioChannel.cs` | Abstract base |
| `Ambient` | `Channels/Ambient.cs` | Ambient audio |
| `Music` | `Channels/Music.cs` | Music playback |
| `SoundEffect` | `Channels/SoundEffect.cs` | Sound effects |
| `Speech` | `Channels/Speech.cs` | Speech/dialogue |
| `UserInterface` | `Channels/UserInterface.cs` | UI sounds |

### Audio Configs
- **Interface:** `IAudioConfig`
- **Abstract:** `TAudioConfig`
- **Concrete:** `AudioConfigAmbient`, `AudioConfigMusic`, `AudioConfigSoundEffect`, `AudioConfigSpeech`, `AudioConfigUI`

### Audio Buffer
- `AudioBuffer` — Audio clip buffer management.
- `Volume` — Volume data storage.
- `SpatialBlending` — 2D/3D spatial blend enum.

---

## Console (`Console/`) — Namespace `GameCreator.Runtime.Console`

### `Console`
- **File:** `Console/Console.cs`
- **Runtime developer console.**
- **Components:** `ConsoleUI` — UI component.

### Commands (`Console/Commands/`)

| Command | File | Description |
|---|---|---|
| `CommandActivate` | `Commands/CommandActivate.cs` | Activate GameObject |
| `CommandApplication` | `Commands/CommandApplication.cs` | App functions |
| `CommandClear` | `Commands/CommandClear.cs` | Clear console |
| `CommandClose` | `Commands/CommandClose.cs` | Close console |
| `CommandDeactivate` | `Commands/CommandDeactivate.cs` | Deactivate GameObject |
| `CommandDestroy` | `Commands/CommandDestroy.cs` | Destroy GameObject |
| `CommandHelp` | `Commands/CommandHelp.cs` | Help listing |
| `CommandSave` | `Commands/CommandSave.cs` | Save game |
| `CommandScene` | `Commands/CommandScene.cs` | Load scene |
| `CommandTime` | `Commands/CommandTime.cs` | Time scale |
| `CommandVisualScripting` | `Commands/CommandVisualScripting.cs` | Run VisualScripting |

### Classes
- `Command`, `Commands`, `Database`, `Input`, `Output`, `Parameter`

### Actions & VisualScripting
- `IAction`, `TAction`, `TActionCollection`, `ActionGameObject`, `ActionGameObjectsCollection`, `ActionOutput`
- `InstructionConsoleClose/Open/Print/Submit/Toggle`

---

## Input System (`Input/`)

### Input Types
**Common:** `TInput`, `TInputButton`, `TInputValue`, `TInputValueFloat`, `TInputValueVector2`

**Input System (New):**
- **Serialization helpers:** `InputActionFromAsset` (`Classes/InputActionFromAsset.cs`) — wraps `InputActionReference`; `InputMapFromAsset` (`Classes/InputMapFromAsset.cs`) — wraps `InputActionMap`
- **Base types:** `TInputButtonInputAction` — base for all Input Action button inputs; `TInputButtonMouse` — base for mouse button inputs
- **Interfaces/types:** `InputButtonAny`, `InputButtonNone`, `InputButtonInputActionHolding/Perform/Start`
- **Input properties:** `InputPropertyButton`, `InputPropertyValueFloat`, `InputPropertyValueVector2`, `TInputProperty`
- **Input values:** `InputValueFloatInputAction`, `InputValueFloatNone`, `InputValueVector2InputAction`, `InputValueVector2None`

**Keyboard:**
- `InputButtonKeyboardPress/Release/Timeout/WhilePressing`
- `InputValueVector2KeyboardArrows`, `InputValueVector2KeyboardWASD`

**Mouse:**
- `InputButtonMouseDoublePress/Release`, `InputButtonMousePress/Release/Timeout/WhilePressing`
- `InputValueFloatMouseScroll/ScrollDown/ScrollUp`
- `InputValueVector2MouseDelta/Position`, `InputValueVector2Scroll`

**Gamepad:**
- `InputValueButtonGamepadPress/Release/Timeout/WhilePressing`
- `InputValueFloatGamepadLeftStick/RightStick`
- `InputValueVector2GamepadLeftStick/RightStick`

**Mobile/Touch:**
- `InputButtonTouchPress/Release/WhilePressing`
- `TInputButtonTouch`
- `InputValueVector2MobileStickLeft/Right/Prefab`
- `TInputValueVector2MobileStick`
- **TouchStick:** `ITouchStick`, `TTouchStick`, `TouchStick`, `TouchStickLeft/Right`, `TouchStickImageStick/Surface`, `TouchStickSkin`, `TouchStickUtils` (utility methods for touch stick calculations)

**Usage (game-specific bindings):**
- `InputButtonCrouch/Interact/Jump/Walk`
- `InputValueVector2MotionConstant/Primary/Secondary`

### Managers
- `InputManager` — Central input management.

### Processors
- `DivideDeltaTimeProcessor`, `DivideScreenSizeProcessor`, `MultiplyDeltaTimeProcessor`, `MultiplyScreenSizeProcessor`

---

## Save System (`Save/`) — Namespace `GameCreator.Runtime.Common.SaveSystem`

### `SaveLoadManager : IGameSave`
- **File:** `Save/Manager/SaveLoadManager.cs`
- **Central save/load manager.**
- **Properties:** `IGameSave[] Savables` — Registered savable objects.
- **Methods:** `void Subscribe(IGameSave)`, `void Unsubscribe(IGameSave)`, `void Save/SaveAsync/Load/LoadAsync/Delete`

### Data Storage
| Class | File | Description |
|---|---|---|
| `IDataStorage` | `DataStorage/IDataStorage.cs` | Storage interface |
| `TDataStorage` | `DataStorage/TDataStorage.cs` | Abstract base |
| `StorageJsonFile` | `DataStorage/StorageJsonFile.cs` | JSON file storage |
| `StoragePlayerPrefs` | `DataStorage/StoragePlayerPrefs.cs` | PlayerPrefs storage |

### Data Encryption
| Class | File |
|---|---|
| `IDataEncryption` | `DataEncryption/IDataEncryption.cs` |
| `TDataEncryption` | `DataEncryption/TDataEncryption.cs` |
| `EncryptionNone` | `DataEncryption/EncryptionNone.cs` |
| `EncryptionCaesar` | `DataEncryption/EncryptionCaesar.cs` |
| `EncryptionXOR` | `DataEncryption/EncryptionXOR.cs` |

### Memories (per-component save state)
| Class | Description |
|---|---|
| `Memories` | Container for all memory types |
| `Memory` (abstract) | Base memory class |
| `Token` (abstract) | Base token class |

**Memory Types:**
- `MemoryComponent`, `MemoryExists`, `MemoryIsActive`, `MemoryLayers`, `MemoryName`, `MemoryTag`
- `TokenComponent`, `TokenExists`, `TokenIsActive`, `TokenLayers`, `TokenName`, `TokenTag`
- **Light:** `MemoryLightColor`, `MemoryLightIntensity`, `TokenLightColor`, `TokenLightIntensity`
- **Transform:** `MemoryPosition`, `MemoryRotation`, `MemoryScale`, `TokenPosition`, `TokenRotation`, `TokenScale`

### Save Classes
- `Scenes`, `Slots` — Scene and slot management.
- `Remember` — Component for auto-saving state.

---

## Managers (`Managers/`)

| Class | File | Description |
|---|---|---|
| `ApplicationManager` | `ApplicationManager.cs` | App lifecycle, early/late execution order constants |
| `AsyncManager` | `AsyncManager.cs` | Async task management, `ExitRequest` flag |
| `EventSystemManager` | `EventSystemManager.cs` | Unity EventSystem management |
| `RoomManager` | `RoomManager.cs` | Scene/room loading |
| `ScheduleManager` | `ScheduleManager.cs` | Delayed/scheduled actions |
| `TimeManager` | `TimeManager.cs` | Time scale control |
| `UpdateManager` | `UpdateManager.cs` | Custom update loop subscriptions |

---

## Polymorphism System (`Polymorphism/`)

### Lists (`Polymorphism/List/`)
- **Interfaces:** `IPolymorphicItem`, `IPolymorphicList`
- **Classes:** `TPolymorphicItem`, `TPolymorphicList`

### Properties (`Polymorphism/Properties/`)

**Property Get classes** (abstract):
- `TPropertyGet` — Base for property getters.
- `IProperty` — Property interface.

**Concrete Get types** (each wraps a specific data type):

| Property | Supported types |
|---|---|
| `PropertyGetAnimation` | `AnimationClip` |
| `PropertyGetAudio` | `AudioClip` |
| `PropertyGetBool` | `bool` |
| `PropertyGetColor` | `Color` |
| `PropertyGetDecimal` | `double` |
| `PropertyGetDirection` | `Vector3` (direction) |
| `PropertyGetGameObject` | `GameObject` |
| `PropertyGetInstantiate` | `GameObject` (instantiation) |
| `PropertyGetInteger` | `int` |
| `PropertyGetLocation` | `Location` |
| `PropertyGetMaterial` | `Material` |
| `PropertyGetPosition` | `Vector3` |
| `PropertyGetRotation` | `Quaternion` |
| `PropertyGetScale` | `Vector3` |
| `PropertyGetScene` | `SceneReference` |
| `PropertyGetShield` | `IShield` |
| `PropertyGetSprite` | `Sprite` |
| `PropertyGetString` | `string` |
| `PropertyGetTexture` | `Texture` |
| `PropertyGetWeapon` | `IWeapon` |

**Property Set classes** (abstract):
- `TPropertySet` — Base for property setters.

**Concrete Set types:**

| Property | Supported types |
|---|---|
| `PropertySetAnimation` | `AnimationClip` |
| `PropertySetAudio` | `AudioClip` |
| `PropertySetBool` | `bool` |
| `PropertySetColor` | `Color` |
| `PropertySetGameObject` | `GameObject` |
| `PropertySetMaterial` | `Material` |
| `PropertySetNumber` | `double` |
| `PropertySetShield` | `IShield` |
| `PropertySetSprite` | `Sprite` |
| `PropertySetString` | `string` |
| `PropertySetTexture` | `Texture` |
| `PropertySetVector3` | `Vector3` |
| `PropertySetWeapon` | `IWeapon` |

**Property Type base classes** — each data type has a base type class defining the source strategy interface:

**Get bases** (`Types/Get/Base/`):
`TPropertyTypeGet` · `PropertyTypeGetAnimation` · `PropertyTypeGetAudio` · `PropertyTypeGetBool` · `PropertyTypeGetColor` · `PropertyTypeGetDecimal` · `PropertyTypeGetDirection` · `PropertyTypeGetGameObject` · `PropertyTypeGetLocation` · `PropertyTypeGetMaterial` · `PropertyTypeGetPosition` · `PropertyTypeGetRotation` · `PropertyTypeGetScale` · `PropertyTypeGetScene` · `PropertyTypeGetShield` · `PropertyTypeGetSprite` · `PropertyTypeGetString` · `PropertyTypeGetTexture` · `PropertyTypeGetWeapon`

**Set bases** (`Types/Set/Base/`):
`TPropertyTypeSet` · `PropertyTypeSetAnimation` · `PropertyTypeSetAudio` · `PropertyTypeSetBool` · `PropertyTypeSetColor` · `PropertyTypeSetGameObject` · `PropertyTypeSetInteger` · `PropertyTypeSetMaterial` · `PropertyTypeSetNumber` · `PropertyTypeSetShield` · `PropertyTypeSetSprite` · `PropertyTypeSetString` · `PropertyTypeSetTexture` · `PropertyTypeSetTransform` · `PropertyTypeSetVector3` · `PropertyTypeSetWeapon`

**Property Type implementations** (hundreds of files under `Types/Get/` and `Types/Set/`) — each data type has multiple source strategies:
- **Get:** Value, Random, Reflection (Field/Property), Conditions, Math operations, etc.

---

## Settings (`Settings/`)

| Class | File | Description |
|---|---|---|
| `Settings` | `Settings.cs` | Global settings singleton |
| `AssetRepository` | `Assets/AssetRepository.cs` | Asset repository base |
| `TAssetRepository` | `Assets/TAssetRepository.cs` | Generic asset repo |
| `IRepository` | `Repositories/IRepository.cs` | Repository interface |
| `TRepository` | `Repositories/TRepository.cs` | Abstract repository |

**General Settings:** `GeneralSettings`, `GeneralRepository`, `GeneralAudio`, `GeneralSave`, `LoadSceneMode`

**Updates:** `UpdatesSettings`, `UpdatesRepository`

**Welcome:** `WelcomeSettings`, `WelcomeRepository`, `WelcomeData`, `WelcomePage`, `WelcomeTextures`

---

## Utilities (`Utilities/`)

### Animation (`Utilities/Animation/`)
| Class | File | Description |
|---|---|---|
| `AnimFloat` | `AnimFloat.cs` | Smooth float interpolation |
| `AnimColor` | `AnimColor.cs` | Smooth color interpolation |
| `AnimQuaternion` | `AnimQuaternion.cs` | Smooth quaternion |
| `AnimVector3` | `AnimVector3.cs` | Smooth Vector3 |
| `Easing` | `Easing.cs` | Easing functions with Type enum |
| `SpringFloat/Pose/Quaternion/Transform/Vector3` | `Spring*/` | Spring physics |
| `Tween`, `TweenRunner`, `TweenInput`, `ITweenInput` | `Tween/` | Tweening system |

### Curves
| Class | File | Description |
|---|---|---|
| `Bezier` | `Curves/Bezier.cs` | Bezier curve math |
| `CatmullRom` | `Curves/CatmullRom.cs` | Catmull-Rom spline |
| `Segment` | `Curves/Segment.cs` | Curve segment |

### Gizmos
| Class | File | Description |
|---|---|---|
| `GizmosArc` (and ~10 others) | `Gizmos/*.cs` | Gizmos drawing utilities (Arc, Arrow, Bounds, Box, Capsule, Circle, Cross, Cylinder, Octahedron, Triangle, Vision) |

### Helpers (`Utilities/Helpers/`)
- **Changers:** `ChangeBool/Color/Decimal/Direction/Integer/Position/Quaternion/Scale`
- **Comparers:** `CompareDirection/Double/GameObjectOrAny/Integer/MinDistanceOrNone/StringOrAny`
- **Enablers:** `TEnablerValue`, `TEnablerValueCommon`, `EnablerAngle180/360/Bool/Double/Float/GameObject/Int/LayerMask/Material/Projection/Ratio/String/Vector3`
- **Location:** `ILocation`, `Location`, `IPosition`, `PositionConstant/Marker/None/Towards`, `IRotation`, `RotationAway/Constant/Direction/Marker/None/Opposite/Same/Towards`
- **Percentage:** `TPercentage`, `PercentageWithLabel`, `PercentageWithoutLabel`
- **Reflection:** `IReflectionMember`, `TReflectionMember`, `TReflectionField/Property` with concrete types for Bool, Color, Double, Float, GameObject, Integer, Material, Quaternion, Sprite, String, Texture, Vector2, Vector3
- **Scene:** `SceneEntries`, `SceneEntry`, `SceneReference`
- **TextArea:** `BaseTextArea`, `TextAreaField`, `TextAreaLabel`, `TextAreaWide`
- **TypeReferences:** `TypeReference`, `TypeReferenceBehaviour`, `TypeReferenceComponent`
- **Others:** `IdPathString`, `IdString`, `LayerMaskValue`, `TagValue`, `TimeMode`, `Transition`, `UseRaycast`

### Extensions
| Class | File | Description |
|---|---|---|
| `IntCounter` | `Extensions/IntCounter.cs` | Counter utility with increment/decrement/reset |
| `Vector3Planes` | `Extensions/Vector3Planes.cs` | Vector3 plane projection helpers (XZ, XY, YZ) |

### Static Utilities
All in `Utilities/Utils/` — general-purpose static helper classes:

| Class | Purpose |
|---|---|
| `AssemblyUtils` | Assembly reflection helpers |
| `CacheUtils` | Generic object caching |
| `CloneUtils` | Deep cloning via serialization |
| `ColorUtils` | Color interpolation and manipulation |
| `ExecutionOrderUtils` | Script execution order management |
| `GameObjectUtils` | GameObject query/comparison helpers |
| `ListUtils` | List shuffle, join, pick operations |
| `MathUtils` | Additional math operations |
| `PathUtils` | Path string manipulation |
| `PerlinNoiseUtils` | Perlin noise generation |
| `PhysicsUtils` | Physics query wrappers |
| `QuaternionUtils` | Quaternion smoothing and conversion |
| `RectTransformUtils` | RectTransform sizing/positioning |
| `SkinMeshUtils` | Skinned mesh transfer utilities |
| `TextUtils` | String formatting helpers |
| `TransformUtils` | Transform manipulation utilities |
| `UIUtils` | Canvas and raycast helpers |
| `Vector2Utils` | Vector2 operations |
| `Vector3Utils` | Vector3 operations (project, reflect, etc.) |

### Runners
| Class | File | Description |
|---|---|---|
| `IRunnerConfig` | `Config/IRunnerConfig.cs` | Runner configuration interface |
| `RunnerConfig` | `Config/RunnerConfig.cs` | Concrete runner configuration |
| `IRunnerLocation` | `Locations/IRunnerLocation.cs` | Location provider interface |
| `RunnerLocationLocation` | `Locations/RunnerLocationLocation.cs` | Use a Location value |
| `RunnerLocationNone` | `Locations/RunnerLocationNone.cs` | No location |
| `RunnerLocationParent` | `Locations/RunnerLocationParent.cs` | Follow parent transform |
| `TRunner` | `Runners/TRunner.cs` | Abstract base for all runners |
| `Runner` | `Runners/Runner.cs` | Concrete runner |
| `RunnerConditionsList` | `Runners/RunnerConditionsList.cs` | Runs a ConditionList |
| `RunnerInstructionsList` | `Runners/RunnerInstructionsList.cs` | Runs an InstructionList |
| `TRun` | `Runners/TRun.cs` | Base runnable operation class |
| `RunEvent` | `Runners/RunEvent.cs` | Event-driven run wrapper |
| `RunnerPool` | `Runners/RunnerPool.cs` | Pooled runner variant |
| `CopyRunner` | `CopyRunner/CopyRunner.cs` | Copies data before executing |
| `TCopyRunner` | `CopyRunner/TCopyRunner.cs` | Generic copy-runner base |

---

## Pool (`Pool/`)

| Class | File | Description |
|---|---|---|
| `PoolManager` | `PoolManager.cs` | Object pool manager |
| `PoolData` | `PoolData.cs` | Pool data container |
| `PoolField` | `PoolField.cs` | Serialized pool reference |
| `PoolInstance` | `PoolInstance.cs` | Pooled instance |

---

## Markers (`Markers/`)

| Class | File | Description |
|---|---|---|
| `Marker` | `Marker.cs` | Navigation/position marker |
| `SpatialHashMarkers` | `SpatialHashMarkers.cs` | Spatial hash for markers |
| `TMarkerType`, `MarkerTypeDirection`, `MarkerTypeInwards` | `Classes/*.cs` | Marker type definitions |

---

## Material Sounds (`MaterialSounds/`)

| Class | File | Description |
|---|---|---|
| `MaterialSounds` | `MaterialSounds.cs` | Material-to-sound mapping |
| `MaterialSoundsAsset` | `MaterialSoundsAsset.cs` | Asset container |
| `MaterialSoundsData` | `MaterialSoundsData.cs` | Runtime data |
| `IMaterialSound`, `MaterialSoundDefault`, `MaterialSoundTexture` | `Types/*.cs` | Sound type definitions |

---

## Signals (`Signals/`)

| Class | File | Description |
|---|---|---|
| `Signals` | `Signals.cs` | Signal manager |
| `Signal` | `Signal.cs` | Individual signal |
| `SignalArgs` | `SignalArgs.cs` | Signal arguments |
| `ISignalReceiver` | `ISignalReceiver.cs` | Receiver interface |

---

## Skins (`Skins/`)

| Class | File | Description |
|---|---|---|
| `Skin` | `Skin.cs` | Skin definition |
| `TSkin` | `TSkin.cs` | Generic skin base |

---

## UI/UnityUI (`UI/UnityUI/`) — Namespace `GameCreator.Runtime.Common.UnityUI`

### Classes
| Class | File | Description |
|---|---|---|
| `TextReference` | `Classes/TextReference.cs` | Unified text reference handling both TMP and Legacy Text components |

### Components
|---|---|---|
| `ButtonInstructions` | `Components/ButtonInstructions.cs` | Button triggers instruction list |
| `DropdownPropertyInteger` | `Components/DropdownPropertyInteger.cs` | Dropdown to int property |
| `DropdownTMPPropertyInteger` | `Components/DropdownTMPPropertyInteger.cs` | TMP dropdown |
| `InputFieldPropertyString` | `Components/InputFieldPropertyString.cs` | Input field to string |
| `InputFieldTMPPropertyString` | `Components/InputFieldTMPPropertyString.cs` | TMP input field |
| `SliderPropertyFloat` | `Components/SliderPropertyFloat.cs` | Slider to float |
| `TextPropertyString` | `Components/TextPropertyString.cs` | Text to string |
| `TogglePropertyBool` | `Components/TogglePropertyBool.cs` | Toggle to bool |

### Events
- `EventCallback` — UI event callback.

### Properties (Get/Set)
**Get UI Properties:**
- `GetBoolUIToggle`, `GetColorUIGraphic`, `GetDecimalInputField/UIButton/UIDropdown/UISlider/UIText`, `GetMaterialUIGraphic`, `GetSpriteUIImage`, `GetStringUIButton/UIDropdown/UIInputField/UIText`

**Set UI Properties:**
- `SetBoolUIToggle`, `SetColorUIGraphic`, `SetNumberUIButton/UIDropdown/UIInputField/UISlider/UIText`, `SetMaterialUIGraphic`, `SetSpriteUIImage`, `SetStringUIButton/UIDropdown/UIInputField/UIText`

---

## Math (`Math/`) — Namespace `GameCreator.Runtime.Common.Mathematics`

### Parser
- `Parser` — Math expression parser.
- `Tokenizer` — Expression tokenizer.

### Symbols
- `ISymbol`, `SymbolBinary`, `SymbolNumber`, `SymbolUnary`

---

## Attributes (`Attributes/`)

### Appearance
| Attribute | Description |
|---|---|
| `HideLabelsInEditorAttribute` | Hides property labels in Inspector |
| `IndentAttribute` | Adds indentation |

### Conditions
| Attribute | Description |
|---|---|
| `ConditionDisableAttribute` | Disables field when condition is met |
| `ConditionDisablePlaymodeAttribute` | Disables field in play mode |
| `ConditionEnableAttribute` | Enables field conditionally |
| `ConditionHideAttribute` | Hides field conditionally |
| `ConditionShowAttribute` | Shows field conditionally |
| `TConditionAttribute` | Base class |

---

## Documentation (`Documentation/`)

### Descriptive Attributes
- `CategoryAttribute`, `DependencyAttribute`, `DescriptionAttribute`, `ExampleAttribute`, `HideInSelectorAttribute`, `ImageAttribute`, `KeywordsAttribute`, `ParameterAttribute`, `RenderPipelineAttribute`, `TitleAttribute`, `VersionAttribute`

### Icons
- **Base:** `IIcon`, `TIcon` — Icon interface and base.
- **Common:** ~276 icon files (`IconAbsolute`, ..., `IconZoomPlus`)
- **Overlays:** ~19 overlay files (`OverlayArrowDown`, ..., `OverlayZ`)

### Interfaces
- `ISearchable` — Searchable item interface.

---

## Args (`Args/`)

### `Args`
- **File:** `Args/Args.cs`
- **Universal context object** threaded through the entire property system. Carries two GameObjects:
  - `GameObject Self` — The "owner" (usually the Trigger/Actions component's GameObject).
  - `GameObject Target` — The "subject" (e.g., the colliding object that triggered the event).
- **Static methods:** `Args.Empty`, `Args.FromSelf(GameObject)`, `Args.FromTarget(GameObject)`

---

## Paths (`Paths/`)

Static constant path definitions for editor and runtime asset locations:

| Class | File | Purpose |
|---|---|---|
| `EditorPaths` | `Paths/EditorPaths.cs` | Editor asset paths (icons, styles, etc.) |
| `RuntimePaths` | `Paths/RuntimePaths.cs` | Runtime asset paths |
| `StyleSheetPaths` | `Paths/StyleSheetPaths.cs` | UI style sheet paths |
| `ToolbarPaths` | `Paths/ToolbarPaths.cs` | Editor toolbar paths |

---

## Shortcuts (`Shortcuts/`)

Global singleton accessors for common game objects:

| Class | File | What it provides |
|---|---|---|
| `ShortcutMainCamera` | `Shortcuts/ShortcutMainCamera.cs` | Quick access to the active `TCamera` instance |
| `ShortcutMainShot` | `Shortcuts/ShortcutMainShot.cs` | Quick access to the main `ShotCamera` |
| `ShortcutPlayer` | `Shortcuts/ShortcutPlayer.cs` | Quick access to the player `Character` instance |

---

## Staging (`Staging/`)

Editor staging and gizmo support:

| Class | File | Description |
|---|---|---|
| `IStageGizmos` | `Staging/IStageGizmos.cs` | Interface for stage gizmo rendering |
| `StagingGizmos` | `Staging/StagingGizmos.cs` | Static gizmo drawing for staging scenes |

---

## Theme (`Theme/`)

| Class | File | Description |
|---|---|---|
| `ColorTheme` | `Theme/ColorTheme.cs` | Enum defining editor color theme identifiers (e.g., `White`, `Black`, `Red`, `Green`, `Blue`, `Yellow`, `Purple`, `Pink`, `Orange`) |
