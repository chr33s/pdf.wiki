[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / [](@chr33s.pdf-fontkit..md) / FontInstance

# Interface: FontInstance

Defined in: [base.ts:27](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L27)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### ascent

> **ascent**: `number`

Defined in: [base.ts:36](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L36)

***

### availableFeatures

> **availableFeatures**: `string`[]

Defined in: [base.ts:59](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L59)

***

### bbox

> **bbox**: `BBox`

Defined in: [base.ts:45](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L45)

***

### capHeight

> **capHeight**: `number`

Defined in: [base.ts:42](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L42)

***

### cff

> **cff**: `unknown`

Defined in: [base.ts:50](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L50)

***

### characterSet

> **characterSet**: `number`[]

Defined in: [base.ts:47](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L47)

***

### copyright

> **copyright**: `string` \| `null`

Defined in: [base.ts:33](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L33)

***

### descent

> **descent**: `number`

Defined in: [base.ts:37](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L37)

***

### directory

> **directory**: `DirectoryData`

Defined in: [base.ts:46](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L46)

***

### familyName

> **familyName**: `string` \| `null`

Defined in: [base.ts:31](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L31)

***

### fonts?

> `optional` **fonts**: `FontInstance`[]

Defined in: [base.ts:77](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L77)

***

### fullName

> **fullName**: `string` \| `null`

Defined in: [base.ts:30](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L30)

***

### head

> **head**: `object`

Defined in: [base.ts:52](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L52)

#### macStyle

> **macStyle**: `object`

##### macStyle.italic

> **italic**: `boolean`

***

### italicAngle

> **italicAngle**: `number`

Defined in: [base.ts:41](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L41)

***

### lineGap

> **lineGap**: `number`

Defined in: [base.ts:38](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L38)

***

### namedVariations

> **namedVariations**: `Record`\<`string`, `VariationSettings`\>

Defined in: [base.ts:49](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L49)

***

### numGlyphs

> **numGlyphs**: `number`

Defined in: [base.ts:44](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L44)

***

### OS/2?

> `optional` **OS/2**: `object`

Defined in: [base.ts:51](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L51)

#### sFamilyClass

> **sFamilyClass**: `number`

***

### post

> **post**: `object`

Defined in: [base.ts:53](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L53)

#### isFixedPitch

> **isFixedPitch**: `boolean`

***

### postscriptName

> **postscriptName**: `string` \| `null`

Defined in: [base.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L29)

***

### subfamilyName

> **subfamilyName**: `string` \| `null`

Defined in: [base.ts:32](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L32)

***

### underlinePosition

> **underlinePosition**: `number`

Defined in: [base.ts:39](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L39)

***

### underlineThickness

> **underlineThickness**: `number`

Defined in: [base.ts:40](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L40)

***

### unitsPerEm

> **unitsPerEm**: `number`

Defined in: [base.ts:35](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L35)

***

### variationAxes

> **variationAxes**: `Record`\<`string`, `unknown`\>

Defined in: [base.ts:48](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L48)

***

### version

> **version**: `string` \| `null`

Defined in: [base.ts:34](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L34)

***

### xHeight

> **xHeight**: `number`

Defined in: [base.ts:43](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L43)

## Methods

### createSubset()

> **createSubset**(): [`Subset`](../wiki/@chr33s.pdf-fontkit..Interface.Subset)

Defined in: [base.ts:73](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L73)

#### Returns

[`Subset`](../wiki/@chr33s.pdf-fontkit..Interface.Subset)

***

### getAvailableFeatures()

> **getAvailableFeatures**(`script?`, `language?`): `string`[]

Defined in: [base.ts:60](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L60)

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

Defined in: [base.ts:76](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L76)

#### Parameters

##### postscriptName

`string` | `VariationSettings`

#### Returns

`FontInstance` \| `null`

***

### getGlyph()

> **getGlyph**(`glyphId`, `codePoints?`): [`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)

Defined in: [base.ts:57](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L57)

#### Parameters

##### glyphId

`number`

##### codePoints?

`number`[]

#### Returns

[`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)

***

### getName()

> **getName**(`key`, `lang?`): `string` \| `null`

Defined in: [base.ts:75](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L75)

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

Defined in: [base.ts:74](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L74)

#### Parameters

##### settings

`string` | `VariationSettings`

#### Returns

`FontInstance`

***

### glyphForCodePoint()

> **glyphForCodePoint**(`codePoint`): [`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)

Defined in: [base.ts:55](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L55)

#### Parameters

##### codePoint

`number`

#### Returns

[`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)

***

### glyphsForString()

> **glyphsForString**(`text`): [`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)[]

Defined in: [base.ts:56](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L56)

#### Parameters

##### text

`string`

#### Returns

[`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)[]

***

### hasGlyphForCodePoint()

> **hasGlyphForCodePoint**(`codePoint`): `boolean`

Defined in: [base.ts:54](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L54)

#### Parameters

##### codePoint

`number`

#### Returns

`boolean`

***

### layout()

#### Call Signature

> **layout**(`text`, `userFeatures?`): `Promise`\<[`GlyphRun`](../wiki/@chr33s.pdf-fontkit..Interface.GlyphRun)\>

Defined in: [base.ts:61](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L61)

##### Parameters

###### text

`string`

###### userFeatures?

`string` | `string`[] | `Record`\<`string`, `boolean`\> | [`TypeFeatures`](../wiki/@chr33s.pdf-fontkit..Interface.TypeFeatures)

##### Returns

`Promise`\<[`GlyphRun`](../wiki/@chr33s.pdf-fontkit..Interface.GlyphRun)\>

#### Call Signature

> **layout**(`text`, `userFeatures?`, `script?`, `language?`, `direction?`): `Promise`\<[`GlyphRun`](../wiki/@chr33s.pdf-fontkit..Interface.GlyphRun)\>

Defined in: [base.ts:65](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L65)

##### Parameters

###### text

`string`

###### userFeatures?

`string` | `string`[] | `Record`\<`string`, `boolean`\> | [`TypeFeatures`](../wiki/@chr33s.pdf-fontkit..Interface.TypeFeatures)

###### script?

`string` | `null`

###### language?

`string` | `null`

###### direction?

`string` | `null`

##### Returns

`Promise`\<[`GlyphRun`](../wiki/@chr33s.pdf-fontkit..Interface.GlyphRun)\>

***

### stringsForGlyph()

> **stringsForGlyph**(`glyphId`): `Promise`\<`string`[]\>

Defined in: [base.ts:58](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L58)

#### Parameters

##### glyphId

`number`

#### Returns

`Promise`\<`string`[]\>

***

### widthOfGlyph()

> **widthOfGlyph**(`glyphId`): `Promise`\<`number`\>

Defined in: [base.ts:72](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/fontkit/src/base.ts#L72)

#### Parameters

##### glyphId

`number`

#### Returns

`Promise`\<`number`\>
