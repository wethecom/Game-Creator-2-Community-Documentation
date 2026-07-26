# Property Get/Set Types

**Namespace:** `GameCreator.Runtime.Perception`

All property types implement `PropertyTypeGet{T}` and are used in the GameCreator property system for visual scripting and inspector fields.

---

## Bool Properties

### `GetBoolAwarenessInStage`
**Category:** `Perception/Awareness In Stage`
**Returns:** `true` if the target's awareness is in any of the specified stages.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_Target` | `PropertyGetGameObject` | The tracked target |
| `m_Stage` | `AwareMask` | Stage(s) to check (bitmask) |

### `GetBoolEvidenceIsTampered`
**Category:** `Perception/Is Evidence Tampered`
**Returns:** `true` if the Evidence component has been tampered.

| Parameter | Type | Description |
|---|---|---|
| `m_Evidence` | `PropertyGetGameObject` | The Evidence component |

---

## Decimal Properties

### `GetDecimalAwareness`
**Category:** `Perception/Awareness`
**Returns:** The awareness value (0–1) from a Perception component for a target.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_Target` | `PropertyGetGameObject` | The tracked target |

### `GetDecimalDinGlobal`
**Category:** `Perception/Din Global`
**Returns:** The global ambient noise intensity (`HearManager.Instance.GlobalDin`).

### `GetDecimalDinIntensityAt`
**Category:** `Perception/Din Intensity At`
**Returns:** The total ambient noise at a Perception's position (global + local din).

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |

### `GetDecimalLuminanceAt`
**Category:** `Perception/Luminance At`
**Returns:** The luminance value at a target's position.

| Parameter | Type | Description |
|---|---|---|
| `m_Target` | `PropertyGetGameObject` | The target to sample luminance at |

### `GetDecimalNoiseAt`
**Category:** `Perception/Noise At`
**Returns:** The noise intensity heard by a Perception (highest across all tags, or for a specific tag).

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_NoiseTag` | `CompareStringOrAny` | Specific noise tag (or "any") |

### `GetDecimalScentAt`
**Category:** `Perception/Scent At`
**Returns:** The scent intensity smelled by a Perception (highest across all tags, or for a specific tag).

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_ScentTag` | `CompareStringOrAny` | Specific scent tag (or "any") |

---

## GameObject Properties

### `GetGameObjectEvidence`
**Category:** `Perception/Evidence`
**Returns:** A direct reference to an `Evidence` component's GameObject.

| Parameter | Type | Description |
|---|---|---|
| `m_Evidence` | `Evidence` | Direct serialized reference |

### `GetGameObjectLastEvidence`
**Category:** `Perception/Last Evidence Noticed`
**Returns:** The last Evidence GameObject noticed by a Perception.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |

### `GetGameObjectPerception`
**Category:** `Perception/Perception`
**Returns:** A direct reference to a `Perception` component's GameObject.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `Perception` | Direct serialized reference |

### `GetGameObjectScentCurrent`
**Category:** `Perception/Current Scent`
**Returns:** The Scent GameObject of the highest intensity scent for a given tag.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_ScentTag` | `PropertyGetString` | Scent tag to look up |

### `GetGameObjectScentNext`
**Category:** `Perception/Follow Scent`
**Returns:** The next Scent GameObject in the trail (follow-up scent from the same source).

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_ScentTag` | `PropertyGetString` | Scent tag to follow |

---

## Position Properties

### `GetPositionLastEvidence`
**Category:** `Perception/Last Evidence Noticed`
**Returns:** The world position of the last noticed Evidence.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |

### `GetPositionLastNoise`
**Category:** `Perception/Last Noise Position`
**Returns:** The position where a specific noise tag was last heard.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_NoiseTag` | `PropertyGetString` | Noise tag |

### `GetPositionLastSeen`
**Category:** `Perception/Last Seen Position`
**Returns:** The last position where a target was seen.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_Target` | `PropertyGetGameObject` | The tracked target |

### `GetPositionScentCurrent`
**Category:** `Perception/Current Scent`
**Returns:** The position of the strongest scent for a given tag.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_ScentTag` | `PropertyGetString` | Scent tag |

### `GetPositionScentNext`
**Category:** `Perception/Follow Scent`
**Returns:** The position of the next scent in the trail.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
| `m_ScentTag` | `PropertyGetString` | Scent tag |

---

## String Properties

### `GetStringLastEvidence`
**Category:** `Perception/Last Evidence Tag`
**Returns:** The tag of the last noticed Evidence.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |

### `GetStringLastNoiseTag`
**Category:** `Perception/Last Noise Tag`
**Returns:** The tag of the last noise heard.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |

### `GetStringScentTagMostIntense`
**Category:** `Perception/Main Scent Tag`
**Returns:** The scent tag with the highest intensity currently smelled. Returns empty string if no scent detected.

| Parameter | Type | Description |
|---|---|---|
| `m_Perception` | `PropertyGetGameObject` | The Perception component |
