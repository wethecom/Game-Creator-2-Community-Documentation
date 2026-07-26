# Properties — Complete Constructor Reference

Every `PropertyGet*` / `PropertySet*` field and every concrete source/target type, with inline constructor examples.

**Companion to:** `Properties.md`

---

# GETTERS (PropertyGet*)

---

## PropertyGetDecimal

### Constant Values

```csharp
new PropertyGetDecimal(0.0)                              // default via implicit
new PropertyGetDecimal(new GetDecimalConstantZero())      // 0
new PropertyGetDecimal(new GetDecimalConstantPointOne())  // 0.1
new PropertyGetDecimal(new GetDecimalConstantPointFive()) // 0.5
new PropertyGetDecimal(new GetDecimalConstantOne())       // 1
new PropertyGetDecimal(new GetDecimalConstantOnePointFive()) // 1.5
new PropertyGetDecimal(new GetDecimalConstantTwo())       // 2
new PropertyGetDecimal(new GetDecimalConstantMinusOne())  // -1
new PropertyGetDecimal(new GetDecimalConstantMinusTwo())  // -2
new PropertyGetDecimal(new GetDecimalConstantMinusPointOne())  // -0.1
new PropertyGetDecimal(new GetDecimalConstantMinusPointFive()) // -0.5
```

### Arbitrary Fixed Value

```csharp
new PropertyGetDecimal(new GetDecimalDecimal(42.5))
new PropertyGetDecimal(new GetDecimalInteger(7))
```

### Random

```csharp
new PropertyGetDecimal(new GetDecimalRandomUnit())          // Random.Range(0f, 1f)
new PropertyGetDecimal(new GetDecimalRandomRange(10, 100))  // Random.Range(min, max)
```

### Conditional (ternary)

```csharp
new PropertyGetDecimal(new GetDecimalCondition(
    new PropertyGetBool(true),
    new PropertyGetDecimal(100),
    new PropertyGetDecimal(0)
)) // returns 100 if condition true, else 0
```

### Input

```csharp
new PropertyGetDecimal(new GetDecimalInputAction(
    new InputActionFromAsset(new InputAssetValue(inputActionReference))
))
```

### Reflection

```csharp
new PropertyGetDecimal(new GetDecimalReflectionFieldFloat(target, typeof(Player), "speed"))
new PropertyGetDecimal(new GetDecimalReflectionFieldInteger(target, typeof(StatsComponent), "level"))
new PropertyGetDecimal(new GetDecimalReflectionFieldDouble(target, typeof(MonoBehaviour), "fieldName"))
new PropertyGetDecimal(new GetDecimalReflectionPropertyFloat(target, typeof(Transform), "position.x"))
new PropertyGetDecimal(new GetDecimalReflectionPropertyInteger(target, typeof(SomeClass), "Count"))
new PropertyGetDecimal(new GetDecimalReflectionPropertyDouble(target, typeof(SomeClass), "Value"))
```

### Time

```csharp
new PropertyGetDecimal(new GetDecimalTimeDeltaTime())
new PropertyGetDecimal(new GetDecimalTimeUnscaledDeltaTime())
new PropertyGetDecimal(new GetDecimalTimeScale())
new PropertyGetDecimal(new GetDecimalTimeRealTime())
new PropertyGetDecimal(new GetDecimalTimeGameTime())
```

### Screen

```csharp
new PropertyGetDecimal(new GetDecimalScreenWidth())
new PropertyGetDecimal(new GetDecimalScreenHeight())
```

### Camera

```csharp
new PropertyGetDecimal(new GetDecimalCameraFoV())
```

### Audio Volumes

```csharp
new PropertyGetDecimal(new GetDecimalVolumeMaster())
new PropertyGetDecimal(new GetDecimalVolumeMusic())
new PropertyGetDecimal(new GetDecimalVolumeSFX())
new PropertyGetDecimal(new GetDecimalVolumeSpeech())
new PropertyGetDecimal(new GetDecimalVolumeUI())
new PropertyGetDecimal(new GetDecimalVolumeAmbient())
new PropertyGetDecimal(new GetDecimalAudioMixer(mixerGroup, "parameterName"))
```

### Light

```csharp
new PropertyGetDecimal(new GetDecimalLightIntensity(light))
new PropertyGetDecimal(new GetDecimalLightRange(light))
```

### Physics

```csharp
new PropertyGetDecimal(new GetDecimalPhysicsGravityEarth())
new PropertyGetDecimal(new GetDecimalPhysicsGravityMars())
new PropertyGetDecimal(new GetDecimalPhysicsGravityMoon())
```

### Transform Components

```csharp
new PropertyGetDecimal(new GetDecimalTransformsPositionX(target))
new PropertyGetDecimal(new GetDecimalTransformsPositionY(target))
new PropertyGetDecimal(new GetDecimalTransformsPositionZ(target))
new PropertyGetDecimal(new GetDecimalTransformsScaleX(target))
new PropertyGetDecimal(new GetDecimalTransformsScaleY(target))
new PropertyGetDecimal(new GetDecimalTransformsScaleZ(target))
new PropertyGetDecimal(new GetDecimalTransformsDirectionX(target))
new PropertyGetDecimal(new GetDecimalTransformsDirectionY(target))
new PropertyGetDecimal(new GetDecimalTransformsDirectionZ(target))
new PropertyGetDecimal(new GetDecimalTransformsChildCount(target))
new PropertyGetDecimal(new GetDecimalTransformsLastChildIndex(target))
```

### Math Operations

```csharp
new PropertyGetDecimal(new GetDecimalMathSum(a, b))
new PropertyGetDecimal(new GetDecimalMathSubtract(a, b))
new PropertyGetDecimal(new GetDecimalMathMultiply(a, b))
new PropertyGetDecimal(new GetDecimalMathDivide(a, b))
new PropertyGetDecimal(new GetDecimalMathModulus(a, b))
new PropertyGetDecimal(new GetDecimalMathPercent(a, b))
new PropertyGetDecimal(new GetDecimalMathClamp(value, min, max))
new PropertyGetDecimal(new GetDecimalMathRound(value))
new PropertyGetDecimal(new GetDecimalMathFloor(value))
new PropertyGetDecimal(new GetDecimalMathCeil(value))
new PropertyGetDecimal(new GetDecimalMathAbsolute(value))
new PropertyGetDecimal(new GetDecimalMathDistance(a, b))
new PropertyGetDecimal(new GetDecimalMathAngle(a, b))
new PropertyGetDecimal(new GetDecimalMathAngleSigned(a, b))
new PropertyGetDecimal(new GetDecimalMathDotProduct(a, b))
```

### Shooter

```csharp
new PropertyGetDecimal(new GetDecimalWind(weapon))
new PropertyGetDecimal(new GetDecimalMunition(weapon))
new PropertyGetDecimal(new GetDecimalInMagazine(weapon))
new PropertyGetDecimal(new GetDecimalInPouch(weapon))
new PropertyGetDecimal(new GetDecimalChargeRatio(weapon))
new PropertyGetDecimal(new GetDecimalLastShotDistance(weapon))
new PropertyGetDecimal(new GetDecimalLastShotCharge(weapon))
new PropertyGetDecimal(new GetDecimalLastShotPierces(weapon))
```

### Stats

```csharp
new PropertyGetDecimal(new GetDecimalStatValue(target, statId))
new PropertyGetDecimal(new GetDecimalStatBase(target, statId))
new PropertyGetDecimal(new GetDecimalStatLastChange(target, statId))
new PropertyGetDecimal(new GetDecimalStatModifiers(target, statId))
new PropertyGetDecimal(new GetDecimalAttributeCurrentValue(target, attrId))
new PropertyGetDecimal(new GetDecimalAttributeMinValue(target, attrId))
new PropertyGetDecimal(new GetDecimalAttributeMaxValue(target, attrId))
new PropertyGetDecimal(new GetDecimalAttributeLastChange(target, attrId))
new PropertyGetDecimal(new GetDecimalAttributeRatio(target, attrId))
new PropertyGetDecimal(new GetDecimalFormula(formula, target))
new PropertyGetDecimal(new GetDecimalLastFormulaResult(formula, target))
new PropertyGetDecimal(new GetDecimalStatusEffectCount(target, statusEffect))
```

### Perception

```csharp
new PropertyGetDecimal(new GetDecimalScentAt(gameObject))
new PropertyGetDecimal(new GetDecimalNoiseAt(gameObject))
new PropertyGetDecimal(new GetDecimalLuminanceAt(gameObject))
new PropertyGetDecimal(new GetDecimalDinIntensityAt(gameObject))
new PropertyGetDecimal(new GetDecimalDinGlobal())
new PropertyGetDecimal(new GetDecimalAwareness(sensor))
```

### Inventory

```csharp
new PropertyGetDecimal(new GetDecimalInventoryBagWealth(bag))
new PropertyGetDecimal(new GetDecimalInventoryBagCurrentWeight(bag))
new PropertyGetDecimal(new GetDecimalInventoryBagMaxWeight(bag))
new PropertyGetDecimal(new GetDecimalInventoryBagRatioWeight(bag))
new PropertyGetDecimal(new GetDecimalInventoryBagAmountItem(bag, item))
new PropertyGetDecimal(new GetDecimalInventoryBagAmountRuntimeItem(bag, runtimeItem))
new PropertyGetDecimal(new GetDecimalInventoryPriceItem(item))
new PropertyGetDecimal(new GetDecimalInventoryLastWealthLooted())
new PropertyGetDecimal(new GetDecimalRuntimeItemPropertyValue(runtimeItem, propertyId))
new PropertyGetDecimal(new GetDecimalItemPropertyValue(item, propertyId))
new PropertyGetDecimal(new GetDecimalInventoryLastAttachmentAttached())
new PropertyGetDecimal(new GetDecimalInventoryLastAttachmentDetached())
new PropertyGetDecimal(new GetDecimalInventoryLastItemEquipProperty(propertyId))
new PropertyGetDecimal(new GetDecimalInventoryLastItemUnequipProperty(propertyId))
new PropertyGetDecimal(new GetDecimalInventoryLastItemUsedProperty(propertyId))
new PropertyGetDecimal(new GetDecimalInventoryLastParentAttached())
new PropertyGetDecimal(new GetDecimalInventoryLastParentDetached())
```

### Quests

```csharp
new PropertyGetDecimal(new GetDecimalTaskValue(quest, taskId))
new PropertyGetDecimal(new GetDecimalTaskMaxValue(quest, taskId))
```

### Behavior

```csharp
new PropertyGetDecimal(new GetDecimalParameter(parameterName))
```

---

## PropertyGetBool

### Constants & Random

```csharp
new PropertyGetBool(true)                          // fixed
new PropertyGetBool(new GetBoolValue(true))
new PropertyGetBool(new GetBoolTrue())             // always true
new PropertyGetBool(new GetBoolFalse())            // always false
new PropertyGetBool(new GetBoolRandom())           // random true/false
```

### Reflection

```csharp
new PropertyGetBool(new GetBoolReflectionFieldBool(target, typeof(Component), "enabled"))
new PropertyGetBool(new GetBoolReflectionPropertyBool(target, typeof(SomeClass), "IsReady"))
```

### Math

```csharp
new PropertyGetBool(new GetBoolMathInvert(source))
new PropertyGetBool(new GetBoolMathBetweenDecimals(value, min, max))
```

### Check Conditions

```csharp
new PropertyGetBool(new GetBoolCheckConditions(branchList, args))
```

### GameObject

```csharp
new PropertyGetBool(new GetBoolGameObjectExists(target))
new PropertyGetBool(new GetBoolGameObjectActive(target))
```

### Melee

```csharp
new PropertyGetBool(new GetBoolMeleeIsBlocking(character))
```

### Perception

```csharp
new PropertyGetBool(new GetBoolEvidenceIsTampered(evidence))
new PropertyGetBool(new GetBoolAwarenessInStage(sensor, stage))
```

### Behavior

```csharp
new PropertyGetBool(new GetBoolParameter(parameterName))
```

---

## PropertyGetString

### Literal / Empty

```csharp
new PropertyGetString("Hello World")
new PropertyGetString(new GetStringString("Hello"))
new PropertyGetString(new GetStringTextArea("Multi\nline"))
new PropertyGetString(new GetStringEmpty())
```

### Random / Generated

```csharp
new PropertyGetString(new GetStringRandom(length))
new PropertyGetString(new GetStringGuid())
new PropertyGetString(new GetStringId())
```

### Name Sources

```csharp
new PropertyGetString(new GetStringTargetName())   // args.Target.name
new PropertyGetString(new GetStringSelfName())     // args.Self.name
new PropertyGetString(new GetStringGameObjectsName(target))
```

### Value Conversion

```csharp
new PropertyGetString(new GetStringValueInteger(42))
new PropertyGetString(new GetStringValueDecimal(3.14))
```

### Date / Version

```csharp
new PropertyGetString(new GetStringDateTime(format))
new PropertyGetString(new GetStringSaveDate(slot))
new PropertyGetString(new GetStringAppVersion())
new PropertyGetString(new GetStringEditorVersion())
```

### Reflection

```csharp
new PropertyGetString(new GetStringReflectionFieldString(target, typeof(Player), "playerName"))
new PropertyGetString(new GetStringReflectionPropertyString(target, typeof(Player), "DisplayName"))
```

### Math (String Operations)

```csharp
new PropertyGetString(new GetStringMathJoin(a, b, separator))
new PropertyGetString(new GetStringMathReplace(text, old, replacement))
new PropertyGetString(new GetStringMathSubstring(text, startIndex, length))
```

### Alias

```csharp
new PropertyGetString(new GetStringAliasID(gameObject))
```

### Inventory (Item strings)

```csharp
new PropertyGetString(new GetStringItemName(item))
new PropertyGetString(new GetStringItemDescription(item))
new PropertyGetString(new GetStringItemPropertyText(item, propertyId))
new PropertyGetString(new GetStringItemPropertyValue(item, propertyId))
new PropertyGetString(new GetStringRuntimeItemName(runtimeItem))
new PropertyGetString(new GetStringRuntimeItemDescription(runtimeItem))
new PropertyGetString(new GetStringRuntimeItemPropertyText(runtimeItem, propertyId))
new PropertyGetString(new GetStringRuntimeItemPropertyValue(runtimeItem, propertyId))
```

### Stats (Stat strings)

```csharp
new PropertyGetString(new GetStringStatName(stat))
new PropertyGetString(new GetStringStatDescription(stat))
new PropertyGetString(new GetStringStatAcronym(stat))
new PropertyGetString(new GetStringStatBase(stat, target))
new PropertyGetString(new GetStringStatLastChange(stat, target))
new PropertyGetString(new GetStringStatValue(stat, target))
new PropertyGetString(new GetStringAttributeName(attribute))
new PropertyGetString(new GetStringAttributeDescription(attribute))
new PropertyGetString(new GetStringAttributeAcronym(attribute))
new PropertyGetString(new GetStringAttributeMinValue(attribute, target))
new PropertyGetString(new GetStringAttributeMaxValue(attribute, target))
new PropertyGetString(new GetStringAttributeCurrentValue(attribute, target))
new PropertyGetString(new GetStringAttributeLastChange(attribute, target))
new PropertyGetString(new GetStringTraitsClass(target))
new PropertyGetString(new GetStringTraitsDescription(target))
new PropertyGetString(new GetStringStatusEffectName(effect))
new PropertyGetString(new GetStringStatusEffectDescription(effect))
new PropertyGetString(new GetStringStatusEffectAcronym(effect))
```

### Dialogue

```csharp
new PropertyGetString(new GetStringCurrentActorName())
new PropertyGetString(new GetStringCurrentActorDescription())
new PropertyGetString(new GetStringPreviousActorName())
new PropertyGetString(new GetStringPreviousActorDescription())
new PropertyGetString(new GetStringActorName(actor))
new PropertyGetString(new GetStringActorDescription(actor))
```

### Perception

```csharp
new PropertyGetString(new GetStringLastNoiseTag())
new PropertyGetString(new GetStringLastEvidence())
new PropertyGetString(new GetStringScentTagMostIntense())
```

### Quests

```csharp
new PropertyGetString(new GetStringQuestName(quest))
new PropertyGetString(new GetStringQuestDescription(quest))
new PropertyGetString(new GetStringTaskName(quest, taskId))
new PropertyGetString(new GetStringTaskDescription(quest, taskId))
```

### Behavior

```csharp
new PropertyGetString(new GetStringParameter(parameterName))
```

---

## PropertyGetGameObject

### Self / Target / Instance

```csharp
new PropertyGetGameObject()                         // none, picks from Inspector
new PropertyGetGameObject(new GetGameObjectNone())
new PropertyGetGameObject(new GetGameObjectInstance())  // args.self
new PropertyGetGameObject(new GetGameObjectSelf())      // args.self
new PropertyGetGameObject(new GetGameObjectTarget())    // args.target
```

### Lookup

```csharp
new PropertyGetGameObject(new GetGameObjectByName("Player"))
new PropertyGetGameObject(new GetGameObjectByTag("Enemy"))
```

### Transform Relationships

```csharp
new PropertyGetGameObject(new GetGameObjectTransform(targetTransform))
new PropertyGetGameObject(new GetGameObjectParent(target))
new PropertyGetGameObject(new GetGameObjectRoot(target))
new PropertyGetGameObject(new GetGameObjectChildByIndex(target, 0))
new PropertyGetGameObject(new GetGameObjectChildByPath(target, "Arm/Hand"))
```

### Reflection

```csharp
new PropertyGetGameObject(new GetGameObjectReflectionFieldObject(target, typeof(Player), "weaponObj"))
new PropertyGetGameObject(new GetGameObjectReflectionPropertyObject(target, typeof(Player), "CurrentTarget"))
```

### Variables

```csharp
new PropertyGetGameObject(new GetGameObjectGlobalNameVariables("PlayerRef"))
new PropertyGetGameObject(new GetGameObjectGlobalListVariables(index))
new PropertyGetGameObject(new GetGameObjectLocalNameVariables(variableHost, "EnemyRef"))
new PropertyGetGameObject(new GetGameObjectLocalListVariables(variableHost, index))
```

### Character-specific

```csharp
new PropertyGetGameObject(new GetGameObjectCharacterModel(character))
new PropertyGetGameObject(new GetGameObjectCharacterBone(character, boneType))
new PropertyGetGameObject(new GetGameObjectCharacterIKTarget(character, ikType))
new PropertyGetGameObject(new GetGameObjectCharacterInteraction(character))
new PropertyGetGameObject(new GetGameObjectCharacterFootstep(character))
new PropertyGetGameObject(new GetGameObjectCharacterPlayer())
```

### Camera

```csharp
new PropertyGetGameObject(new GetGameObjectCameraMain())
new PropertyGetGameObject(new GetGameObjectCamera())
new PropertyGetGameObject(new GetGameObjectCameraShot())
new PropertyGetGameObject(new GetGameObjectCameraShotMain())
```

### Marker

```csharp
new PropertyGetGameObject(new GetGameObjectMarker(marker))
```

### Last Instantiated

```csharp
new PropertyGetGameObject(new GetGameObjectLastInstantiated())
```

### Inventory

```csharp
new PropertyGetGameObject(new GetGameObjectInventoryBag(bag))
```

### Shooter

```csharp
new PropertyGetGameObject(new GetGameObjectWeapon())
```

### Dialogue

```csharp
new PropertyGetGameObject(new GetGameObjectCurrentActor())
```

### Behavior

```csharp
new PropertyGetGameObject(new GetGameObjectParameter(parameterName))
```

---

## PropertyGetPosition

### Fixed / Named

```csharp
new PropertyGetPosition(Vector3.zero)                       // implicit
new PropertyGetPosition(new GetPositionConstant(pos))
new PropertyGetPosition(new GetPositionTarget())            // args.target position
new PropertyGetPosition(new GetPositionSelf())              // args.self position
```

### Marker

```csharp
new PropertyGetPosition(new GetPositionMarker(marker))
```

### Random

```csharp
new PropertyGetPosition(new GetPositionRandomSphere(center, radius))
new PropertyGetPosition(new GetPositionRandomBox(center, size))
```

### Character-relative

```csharp
new PropertyGetPosition(new GetPositionCharacter(character))
new PropertyGetPosition(new GetPositionCharacterBone(character, bone))
new PropertyGetPosition(new GetPositionCharacterBottom(character))
new PropertyGetPosition(new GetPositionCharacterTop(character))
```

### Camera

```csharp
new PropertyGetPosition(new GetPositionCamera())
```

---

## PropertyGetDirection

### Fixed

```csharp
new PropertyGetDirection(Vector3.forward)                  // implicit
new PropertyGetDirection(new GetDirectionConstant(dir))
```

### Self/Target Directions

```csharp
new PropertyGetDirection(new GetDirectionSelf())            // args.Self.transform.forward
new PropertyGetDirection(new GetDirectionTarget())          // args.Target.transform.forward
new PropertyGetDirection(new GetDirectionSelfToTarget())    // Target.pos - Self.pos
new PropertyGetDirection(new GetDirectionTargetToSelf())    // Self.pos - Target.pos
```

### Camera

```csharp
new PropertyGetDirection(new GetDirectionCamera())
```

### Random

```csharp
new PropertyGetDirection(new GetDirectionRandomSphere())    // uniform on sphere
new PropertyGetDirection(new GetDirectionRandomBox())       // uniform on box surface
new PropertyGetDirection(new GetDirectionRandomCircle())    // uniform on circle
```

### Character-specific

```csharp
new PropertyGetDirection(new GetDirectionCharacterFacing(character))
new PropertyGetDirection(new GetDirectionCharacterInput(character))
new PropertyGetDirection(new GetDirectionCharacterLocalInput(character))
new PropertyGetDirection(new GetDirectionCharacterMoving(character))
```

---

## PropertyGetRotation

```csharp
new PropertyGetRotation(Quaternion.identity)
new PropertyGetRotation(new GetRotationConstant(rot))
new PropertyGetRotation(new GetRotationTarget())           // args.Target rotation
new PropertyGetRotation(new GetRotationSelf())             // args.Self rotation
new PropertyGetRotation(new GetRotationReflectionField(target, typeof(Transform), "rotation"))
```

---

## PropertyGetScale

```csharp
new PropertyGetScale(Vector3.one)
new PropertyGetScale(new GetScaleConstant(scale))
new PropertyGetScale(new GetScaleTarget())                 // args.Target lossyScale
new PropertyGetScale(new GetScaleSelf())                   // args.Self lossyScale
new PropertyGetScale(new GetScaleReflectionField(target, typeof(Transform), "localScale"))
```

---

## PropertyGetColor

```csharp
new PropertyGetColor(Color.red)
new PropertyGetColor(new GetColorConstant(Color.cyan))
new PropertyGetColor(new GetColorReflectionField(target, typeof(Renderer), "material.color"))
new PropertyGetColor(new GetColorReflectionProperty(target, typeof(SomeClass), "TintColor"))
new PropertyGetColor(new GetColorLightColor(light))
```

---

## PropertyGetMaterial

```csharp
new PropertyGetMaterial(new GetMaterialConstant(material))
new PropertyGetMaterial(new GetMaterialReflectionField(target, typeof(Renderer), "sharedMaterial"))
new PropertyGetMaterial(new GetMaterialRendererMaterial(renderer))
new PropertyGetMaterial(new GetMaterialRendererSharedMaterial(renderer))
```

---

## PropertyGetTexture

```csharp
new PropertyGetTexture(new GetTextureConstant(texture))
new PropertyGetTexture(new GetTextureReflectionField(target, typeof(Renderer), "material.mainTexture"))
```

---

## PropertyGetSprite

```csharp
new PropertyGetSprite(new GetSpriteConstant(sprite))
new PropertyGetSprite(new GetSpriteReflectionField(target, typeof(SpriteRenderer), "sprite"))
new PropertyGetSprite(new GetSpriteUIImage(image))
```

---

## PropertyGetAudio

```csharp
new PropertyGetAudio(new GetAudioConstant(clip))
new PropertyGetAudio(new GetAudioReflectionField(target, typeof(AudioSource), "clip"))
```

---

## PropertyGetAnimation

```csharp
new PropertyGetAnimation(new GetAnimationConstant(clip))
new PropertyGetAnimation(new GetAnimationReflectionField(target, typeof(Animator), "clip"))
```

---

## PropertyGetScene

```csharp
new PropertyGetScene(new GetSceneConstant(buildIndex))
new PropertyGetScene(new GetSceneActive())
new PropertyGetScene(new GetSceneReflectionField(target, typeof(SomeMono), "scene"))
```

---

## PropertyGetLocation (Core)

```csharp
// Location is a struct that pairs a GameObject + optional offset/rotation
new PropertyGetLocation(new GetLocationNone())
new PropertyGetLocation(new GetLocationPosition(pos))
new PropertyGetLocation(new GetLocationTarget())
new PropertyGetLocation(new GetLocationSelf())
new PropertyGetLocation(new GetLocationMarker(marker))
```

---

## Package-Specific Get Fields

### PropertyGetWeapon (Core)

```csharp
new PropertyGetWeapon(new GetWeaponNone())
new PropertyGetWeapon(new GetWeaponLastAttached())
new PropertyGetWeapon(new GetWeaponLastDetached())
new PropertyGetWeapon(new GetWeaponLastUsed())
new PropertyGetWeapon(new GetWeaponEquipped(character, index))
```

### PropertyGetShield (Core)

```csharp
new PropertyGetShield(new GetShieldNone())
new PropertyGetShield(new GetShieldLastAttached())
new PropertyGetShield(new GetShieldLastDetached())
new PropertyGetShield(new GetShieldEquipped(character))
```

### PropertyGetSkill (Melee)

```csharp
new PropertyGetSkill(new GetSkillNone())
new PropertyGetSkill(new GetSkillLastAttack())
new PropertyGetSkill(new GetSkillLastParried())
new PropertyGetSkill(new GetSkillSkill())
```

### PropertyGetQuest (Quests)

```csharp
new PropertyGetQuest(new GetQuestNone())
new PropertyGetQuest(new GetQuestLastActivated())
new PropertyGetQuest(new GetQuestLastCompleted())
new PropertyGetQuest(new GetQuestLastAbandoned())
new PropertyGetQuest(new GetQuestLastFailed())
new PropertyGetQuest(new GetQuestQuest())
```

### PropertyGetItem (Inventory)

```csharp
new PropertyGetItem(new GetItemNone())
new PropertyGetItem(new GetItemLastAdded())
new PropertyGetItem(new GetItemLastRemoved())
new PropertyGetItem(new GetItemLastUsed())
new PropertyGetItem(new GetItemLastEquipped())
new PropertyGetItem(new GetItemLastUnequipped())
new PropertyGetItem(new GetItemItem())
```

### PropertyGetRuntimeItem (Inventory)

```csharp
new PropertyGetRuntimeItem(new GetRuntimeItemNone())
new PropertyGetRuntimeItem(new GetRuntimeItemLastAdded())
new PropertyGetRuntimeItem(new GetRuntimeItemLastRemoved())
new PropertyGetRuntimeItem(new GetRuntimeItemLastUsed())
new PropertyGetRuntimeItem(new GetRuntimeItemLastEquipped())
new PropertyGetRuntimeItem(new GetRuntimeItemLastUnequipped())
new PropertyGetRuntimeItem(new GetRuntimeItemRuntimeItem())
```

### PropertyGetLootTable (Inventory)

```csharp
new PropertyGetLootTable(new GetLootTableNone())
new PropertyGetLootTable(new GetLootTableLastLooted())
new PropertyGetLootTable(new GetLootTableLootTable())
```

### PropertyGetStat (Stats)

```csharp
new PropertyGetStat(new GetStatNone())
new PropertyGetStat(new GetStatStat())
```

### PropertyGetAttribute (Stats)

```csharp
new PropertyGetAttribute(new GetAttributeNone())
new PropertyGetAttribute(new GetAttributeAttribute())
```

### PropertyGetFormula (Stats)

```csharp
new PropertyGetFormula(new GetFormulaNone())
new PropertyGetFormula(new GetFormulaFormula())
```

### PropertyGetStatusEffect (Stats)

```csharp
new PropertyGetStatusEffect(new GetStatusEffectNone())
new PropertyGetStatusEffect(new GetStatusEffectLastAdded())
new PropertyGetStatusEffect(new GetStatusEffectLastRemoved())
new PropertyGetStatusEffect(new GetStatusEffectStatusEffect())
```

---

# SETTERS (PropertySet*)

---

## PropertySetNumber

```csharp
new PropertySetNumber(new SetNumberNone())                       // does nothing
new PropertySetNumber(new SetNumberReflectionFieldInteger(target, typeof(Stats), "level"))
new PropertySetNumber(new SetNumberReflectionFieldFloat(target, typeof(Health), "currentHealth"))
new PropertySetNumber(new SetNumberReflectionFieldDouble(target, typeof(SomeClass), "Value"))
new PropertySetNumber(new SetNumberReflectionPropertyInteger(target, typeof(Stats), "Level"))
new PropertySetNumber(new SetNumberReflectionPropertyFloat(target, typeof(Health), "CurrentHealth"))
new PropertySetNumber(new SetNumberReflectionPropertyDouble(target, typeof(SomeClass), "Value"))
new PropertySetNumber(new SetNumberVolumeMaster(value))
new PropertySetNumber(new SetNumberVolumeMusic(value))
new PropertySetNumber(new SetNumberVolumeSFX(value))
new PropertySetNumber(new SetNumberVolumeSpeech(value))
new PropertySetNumber(new SetNumberVolumeUI(value))
new PropertySetNumber(new SetNumberVolumeAmbient(value))
new PropertySetNumber(new SetNumberLightIntensity(light, value))
new PropertySetNumber(new SetNumberLightRange(light, value))
new PropertySetNumber(new SetNumberAudioMixer(mixer, parameter, value))

// Shooter
new PropertySetNumber(new SetNumberMunition(weapon, value))
new PropertySetNumber(new SetNumberInMagazine(weapon, value))

// Stats
new PropertySetNumber(new SetNumberStat(target, statId, value))
new PropertySetNumber(new SetNumberAttribute(target, attrId, value))

// Inventory
new PropertySetNumber(new SetNumberInventoryWealth(bag, value))
new PropertySetNumber(new SetNumberInventoryItemInBag(bag, item, amount))
new PropertySetNumber(new SetNumberRuntimeItemPropertyValue(runtimeItem, propertyId, value))
new PropertySetNumber(new SetNumberItemPropertyValue(item, propertyId, value))

// Behavior
new PropertySetNumber(new SetNumberParameter(parameterName))
```

---

## PropertySetBool

```csharp
new PropertySetBool(new SetBoolNone())
new PropertySetBool(new SetBoolReflectionFieldBool(target, typeof(GameObject), "activeSelf"))
new PropertySetBool(new SetBoolReflectionPropertyBool(target, typeof(SomeClass), "IsReady"))
new PropertySetBool(new SetBoolParameter(parameterName))
```

---

## PropertySetString

```csharp
new PropertySetString(new SetStringNone())
new PropertySetString(new SetStringReflectionFieldString(target, typeof(Player), "playerName"))
new PropertySetString(new SetStringReflectionPropertyString(target, typeof(Player), "DisplayName"))
new PropertySetString(new SetStringItemPropertyText(item, propertyId, value))
new PropertySetString(new SetStringRuntimeItemPropertyText(runtimeItem, propertyId, value))
new PropertySetString(new SetStringParameter(parameterName))
```

---

## PropertySetVector3

```csharp
new PropertySetVector3(new SetVector3None())
new PropertySetVector3(new SetVector3ReflectionFieldVector3(target, typeof(Transform), "position"))
new PropertySetVector3(new SetVector3ReflectionPropertyVector3(target, typeof(Transform), "position"))
new PropertySetVector3(new SetVector3ReflectionFieldPosition(target, typeof(SomeClass), "spawnPoint"))
new PropertySetVector3(new SetVector3ReflectionPropertyPosition(target, typeof(SomeClass), "SpawnPoint"))
new PropertySetVector3(new SetVector3Parameter(parameterName))
```

---

## PropertySetColor

```csharp
new PropertySetColor(new SetColorNone())
new PropertySetColor(new SetColorReflectionFieldColor(target, typeof(Light), "color"))
new PropertySetColor(new SetColorReflectionPropertyColor(target, typeof(SomeClass), "LightColor"))
new PropertySetColor(new SetColorLightColor(light, Color.red))
```

---

## PropertySetGameObject

```csharp
new PropertySetGameObject(new SetGameObjectNone())
```

---

## PropertySetMaterial / Texture / Sprite / Audio / Animation

```csharp
new PropertySetMaterial(new SetMaterialNone())
new PropertySetMaterial(new SetMaterialReflectionField(target, typeof(Renderer), "sharedMaterial"))
new PropertySetTexture(new SetTextureNone())
new PropertySetTexture(new SetTextureReflectionField(target, typeof(Renderer), "material.mainTexture"))
new PropertySetSprite(new SetSpriteNone())
new PropertySetSprite(new SetSpriteReflectionField(target, typeof(SpriteRenderer), "sprite"))
new PropertySetAudio(new SetAudioNone())
new PropertySetAudio(new SetAudioReflectionField(target, typeof(AudioSource), "clip"))
new PropertySetAnimation(new SetAnimationNone())
new PropertySetAnimation(new SetAnimationReflectionField(target, typeof(Animator), "runtimeAnimatorController"))
```

---

## Package-Specific Set Fields

### PropertySetWeapon (Core)

```csharp
new PropertySetWeapon(new SetWeaponNone())
new PropertySetWeapon(new SetWeaponLastAttached(weapon))
new PropertySetWeapon(new SetWeaponLastDetached(weapon))
new PropertySetWeapon(new SetWeaponLastUsed(weapon))
new PropertySetWeapon(new SetWeaponEquipped(character, index, weapon))
```

### PropertySetShield (Core)

```csharp
new PropertySetShield(new SetShieldNone())
new PropertySetShield(new SetShieldLastAttached(shield))
new PropertySetShield(new SetShieldLastDetached(shield))
new PropertySetShield(new SetShieldEquipped(character, shield))
```

### PropertySetSkill (Melee)

```csharp
new PropertySetSkill(new SetSkillNone())
new PropertySetSkill(new SetSkillLastAttack(skill))
new PropertySetSkill(new SetSkillSkill(skill))
```

### PropertySetQuest (Quests)

```csharp
new PropertySetQuest(new SetQuestNone())
new PropertySetQuest(new SetQuestQuest(quest))
```

### PropertySetItem (Inventory)

```csharp
new PropertySetItem(new SetItemNone())
new PropertySetItem(new SetItemItem(item))
```

### PropertySetRuntimeItem (Inventory)

```csharp
new PropertySetRuntimeItem(new SetRuntimeItemNone())
new PropertySetRuntimeItem(new SetRuntimeItemRuntimeItem(runtimeItem))
```

### PropertySetLootTable (Inventory)

```csharp
new PropertySetLootTable(new SetLootTableNone())
new PropertySetLootTable(new SetLootTableLootTable(table))
```

### PropertySetStat (Stats)

```csharp
new PropertySetStat(new SetStatNone())
new PropertySetStat(new SetStatStat(stat))
```

### PropertySetAttribute (Stats)

```csharp
new PropertySetAttribute(new SetAttributeNone())
new PropertySetAttribute(new SetAttributeAttribute(attribute))
```

### PropertySetFormula (Stats)

```csharp
new PropertySetFormula(new SetFormulaNone())
new PropertySetFormula(new SetFormulaFormula(formula))
```

### PropertySetStatusEffect (Stats)

```csharp
new PropertySetStatusEffect(new SetStatusEffectNone())
new PropertySetStatusEffect(new SetStatusEffectStatusEffect(effect))
```

---

# Variables as Properties

PropertyGet* and PropertySet* can read/write variables without knowing their storage type:

```csharp
// Reading from variables (shown as concrete types, but these are the Get*Variable* subclasses)
new PropertyGetDecimal(new GetDecimalGlobalName("Gold"))
new PropertyGetDecimal(new GetDecimalGlobalList(0))
new PropertyGetDecimal(new GetDecimalLocalName(variableHost, "PlayerHealth"))
new PropertyGetDecimal(new GetDecimalLocalList(variableHost, 0))

new PropertyGetBool(new GetBoolGlobalName("IsGamePaused"))
new PropertyGetBool(new GetBoolGlobalList(0))
new PropertyGetBool(new GetBoolLocalName(variableHost, "DoorOpen"))
new PropertyGetBool(new GetBoolLocalList(variableHost, 0))

new PropertyGetString(new GetStringGlobalName("PlayerName"))
new PropertyGetString(new GetStringGlobalList(0))
new PropertyGetString(new GetStringLocalName(variableHost, "CurrentZone"))
new PropertyGetString(new GetStringLocalList(variableHost, 0))

new PropertyGetGameObject(new GetGameObjectGlobalName("BossTarget"))
new PropertyGetGameObject(new GetGameObjectGlobalList(0))
new PropertyGetGameObject(new GetGameObjectLocalName(variableHost, "Target"))
new PropertyGetGameObject(new GetGameObjectLocalList(variableHost, 0))

new PropertyGetPosition(new GetPositionGlobalName("SpawnPoint"))
new PropertyGetPosition(new GetPositionLocalName(variableHost, "Checkpoint"))

new PropertyGetDirection(new GetDirectionGlobalName("WindDir"))
new PropertyGetDirection(new GetDirectionLocalName(variableHost, "CurrentDir"))

// Writing to variables
new PropertySetNumber(new SetNumberGlobalName("Gold"))
new PropertySetNumber(new SetNumberGlobalList(0))
new PropertySetNumber(new SetNumberLocalName(variableHost, "PlayerHealth"))
new PropertySetNumber(new SetNumberLocalList(variableHost, 0))

new PropertySetBool(new SetBoolGlobalName("IsGamePaused"))
new PropertySetBool(new SetBoolGlobalList(0))
new PropertySetBool(new SetBoolLocalName(variableHost, "DoorOpen"))
new PropertySetBool(new SetBoolLocalList(variableHost, 0))

new PropertySetString(new SetStringGlobalName("PlayerName"))
new PropertySetString(new SetStringGlobalList(0))
new PropertySetString(new SetStringLocalName(variableHost, "CurrentZone"))
new PropertySetString(new SetStringLocalList(variableHost, 0))

new PropertySetVector3(new SetVector3GlobalName("SpawnPoint"))
new PropertySetVector3(new SetVector3LocalName(variableHost, "Checkpoint"))
```

---

# UI Properties

```csharp
// Decimal from/to UI
new PropertyGetDecimal(new GetDecimalUISlider(slider))
new PropertySetNumber(new SetNumberUISlider(slider, value))

// Bool from/to UI
new PropertyGetBool(new GetBoolUIToggle(toggle))
new PropertySetBool(new SetBoolUIToggle(toggle, value))

// String from/to UI
new PropertyGetString(new GetStringUIButton(button))
new PropertyGetString(new GetStringUIDropdown(dropdown))
new PropertyGetString(new GetStringUIInputField(input))
new PropertyGetString(new GetStringUIText(text))
new PropertySetString(new SetStringUIButton(button, value))
new PropertySetString(new SetStringUIDropdown(dropdown, value))
new PropertySetString(new SetStringUIInputField(input, value))
new PropertySetString(new SetStringUIText(text, value))
```

---

# PropertyGetInstantiate (special wrapper)

Creates a new instance of a prefab and returns it as a GameObject property:

```csharp
new PropertyGetInstantiate(
    new PropertyGetGameObject(prefab),
    new PropertyGetPosition(spawnPos),
    new PropertyGetRotation(spawnRot)
)
```
