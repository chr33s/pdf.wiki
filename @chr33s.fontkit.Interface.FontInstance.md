[@chr33s/pdf](../wiki/Home) / [@chr33s/fontkit](../wiki/@chr33s.fontkit) / FontInstance

# Interface: FontInstance

Defined in: [base.ts:25](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L25)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### ascent

> **ascent**: `number`

Defined in: [base.ts:34](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L34)

***

### availableFeatures

> **availableFeatures**: `string`[]

Defined in: [base.ts:57](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L57)

***

### bbox

> **bbox**: `BBox`

Defined in: [base.ts:43](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L43)

***

### capHeight

> **capHeight**: `number`

Defined in: [base.ts:40](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L40)

***

### cff

> **cff**: `unknown`

Defined in: [base.ts:48](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L48)

***

### characterSet

> **characterSet**: `number`[]

Defined in: [base.ts:45](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L45)

***

### copyright

> **copyright**: `string` \| `null`

Defined in: [base.ts:31](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L31)

***

### descent

> **descent**: `number`

Defined in: [base.ts:35](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L35)

***

### directory

> **directory**: `DirectoryData`

Defined in: [base.ts:44](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L44)

***

### familyName

> **familyName**: `string` \| `null`

Defined in: [base.ts:29](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L29)

***

### fonts?

> `optional` **fonts**: `FontInstance`[]

Defined in: [base.ts:71](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L71)

***

### fullName

> **fullName**: `string` \| `null`

Defined in: [base.ts:28](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L28)

***

### head

> **head**: `object`

Defined in: [base.ts:50](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L50)

#### macStyle

> **macStyle**: `object`

##### macStyle.italic

> **italic**: `boolean`

***

### italicAngle

> **italicAngle**: `number`

Defined in: [base.ts:39](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L39)

***

### lineGap

> **lineGap**: `number`

Defined in: [base.ts:36](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L36)

***

### namedVariations

> **namedVariations**: `Record`\<`string`, `VariationSettings`\>

Defined in: [base.ts:47](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L47)

***

### numGlyphs

> **numGlyphs**: `number`

Defined in: [base.ts:42](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L42)

***

### OS/2?

> `optional` **OS/2**: `object`

Defined in: [base.ts:49](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L49)

#### sFamilyClass

> **sFamilyClass**: `number`

***

### post

> **post**: `object`

Defined in: [base.ts:51](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L51)

#### isFixedPitch

> **isFixedPitch**: `boolean`

***

### postscriptName

> **postscriptName**: `string` \| `null`

Defined in: [base.ts:27](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L27)

***

### subfamilyName

> **subfamilyName**: `string` \| `null`

Defined in: [base.ts:30](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L30)

***

### underlinePosition

> **underlinePosition**: `number`

Defined in: [base.ts:37](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L37)

***

### underlineThickness

> **underlineThickness**: `number`

Defined in: [base.ts:38](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L38)

***

### unitsPerEm

> **unitsPerEm**: `number`

Defined in: [base.ts:33](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L33)

***

### variationAxes

> **variationAxes**: `Record`\<`string`, `unknown`\>

Defined in: [base.ts:46](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L46)

***

### version

> **version**: `string` \| `null`

Defined in: [base.ts:32](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L32)

***

### xHeight

> **xHeight**: `number`

Defined in: [base.ts:41](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L41)

## Methods

### createSubset()

> **createSubset**(): [`Subset`](../wiki/@chr33s.fontkit.Interface.Subset)

Defined in: [base.ts:67](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L67)

#### Returns

[`Subset`](../wiki/@chr33s.fontkit.Interface.Subset)

***

### getAvailableFeatures()

> **getAvailableFeatures**(`script?`, `language?`): `string`[]

Defined in: [base.ts:58](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L58)

#### Parameters

##### script?

`string` | `null`

##### language?

`string` | `null`

#### Returns

`string`[]

***

### getFont()

> **getFont**(`postscriptName`): `FontInstance` \| `null`

Defined in: [base.ts:70](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L70)

#### Parameters

##### postscriptName

`string` | `VariationSettings`

#### Returns

`FontInstance` \| `null`

***

### getGlyph()

> **getGlyph**(`glyphId`, `codePoints?`): [`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)

Defined in: [base.ts:55](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L55)

#### Parameters

##### glyphId

`number`

##### codePoints?

`number`[]

#### Returns

[`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)

***

### getName()

> **getName**(`key`, `lang?`): `string` \| `null`

Defined in: [base.ts:69](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L69)

#### Parameters

##### key

`string`

##### lang?

`string`

#### Returns

`string` \| `null`

***

### getVariation()

> **getVariation**(`settings`): `FontInstance`

Defined in: [base.ts:68](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L68)

#### Parameters

##### settings

`string` | `VariationSettings`

#### Returns

`FontInstance`

***

### glyphForCodePoint()

> **glyphForCodePoint**(`codePoint`): [`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)

Defined in: [base.ts:53](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L53)

#### Parameters

##### codePoint

`number`

#### Returns

[`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)

***

### glyphsForString()

> **glyphsForString**(`text`): [`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)[]

Defined in: [base.ts:54](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L54)

#### Parameters

##### text

`string`

#### Returns

[`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)[]

***

### hasGlyphForCodePoint()

> **hasGlyphForCodePoint**(`codePoint`): `boolean`

Defined in: [base.ts:52](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L52)

#### Parameters

##### codePoint

`number`

#### Returns

`boolean`

***

### layout()

> **layout**(`text`, `userFeatures?`, `script?`, `language?`, `direction?`): [`GlyphRun`](../wiki/@chr33s.fontkit.Interface.GlyphRun)

Defined in: [base.ts:59](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L59)

#### Parameters

##### text

`string`

##### userFeatures?

`string` | `string`[] | `Record`\<`string`, `boolean`\>

##### script?

`string` | `null`

##### language?

`string` | `null`

##### direction?

`string` | `null`

#### Returns

[`GlyphRun`](../wiki/@chr33s.fontkit.Interface.GlyphRun)

***

### stringsForGlyph()

> **stringsForGlyph**(`glyphId`): `string`[]

Defined in: [base.ts:56](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L56)

#### Parameters

##### glyphId

`number`

#### Returns

`string`[]

***

### widthOfGlyph()

> **widthOfGlyph**(`glyphId`): `number`

Defined in: [base.ts:66](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L66)

#### Parameters

##### glyphId

`number`

#### Returns

`number`
