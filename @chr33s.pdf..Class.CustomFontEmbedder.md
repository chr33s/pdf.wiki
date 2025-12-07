[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / CustomFontEmbedder

# Class: CustomFontEmbedder

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L16)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/devongovett/pdfkit/blob/e71edab0dd4657b5a767804ba86c94c58d01fbca/lib/image/jpeg.coffee

## Extended by

- [`CustomFontSubsetEmbedder`](../wiki/@chr33s.pdf..Class.CustomFontSubsetEmbedder)

## Constructors

### Constructor

> `protected` **new CustomFontEmbedder**(`font`, `fontData`, `customName?`, `fontFeatures?`): `CustomFontEmbedder`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L37)

#### Parameters

##### font

[`Font`](../wiki/@chr33s.pdf-fontkit..Interface.Font)

##### fontData

`Uint8Array`

##### customName?

`string`

##### fontFeatures?

[`TypeFeatures`](../wiki/@chr33s.pdf-fontkit..Interface.TypeFeatures)

#### Returns

`CustomFontEmbedder`

## Properties

### baseFontName

> `protected` **baseFontName**: `string`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:34](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L34)

***

### customName

> `readonly` **customName**: `string` \| `undefined`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:31](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L31)

***

### font

> `readonly` **font**: [`Font`](../wiki/@chr33s.pdf-fontkit..Interface.Font)

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:27](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L27)

***

### fontData

> `readonly` **fontData**: `Uint8Array`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:29](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L29)

***

### fontFeatures

> `readonly` **fontFeatures**: [`TypeFeatures`](../wiki/@chr33s.pdf-fontkit..Interface.TypeFeatures) \| `undefined`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:32](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L32)

***

### fontName

> `readonly` **fontName**: `string`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:30](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L30)

***

### glyphCache

> `protected` **glyphCache**: [`Cache`](../wiki/@chr33s.pdf..Class.Cache)\<[`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)[]\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:35](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L35)

***

### scale

> `readonly` **scale**: `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:28](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L28)

## Methods

### computeWidths()

> `protected` **computeWidths**(): (`number` \| `number`[])[]

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:201](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L201)

#### Returns

(`number` \| `number`[])[]

***

### embedCIDFontDict()

> `protected` **embedCIDFontDict**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:132](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L132)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### embedFontDescriptor()

> `protected` **embedFontDescriptor**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:152](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L152)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### embedFontDict()

> `protected` **embedFontDict**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:107](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L107)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### embedFontStream()

> `protected` **embedFontStream**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:184](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L184)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:102](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L102)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### embedUnicodeCmap()

> `protected` **embedUnicodeCmap**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:191](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L191)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### encodeGlyphs()

> **encodeGlyphs**(`glyphs`): `number`[]

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:64](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L64)

#### Parameters

##### glyphs

[`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)[]

#### Returns

`number`[]

***

### encodeText()

> **encodeText**(`text`): `Promise`\<[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:58](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L58)

Encode the JavaScript string into this font. (JavaScript encodes strings in
Unicode, but embedded fonts use their own custom encodings)

#### Parameters

##### text

`string`

#### Returns

`Promise`\<[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)\>

***

### glyphId()

> `protected` **glyphId**(`glyph?`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:197](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L197)

#### Parameters

##### glyph?

[`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)

#### Returns

`number`

***

### heightOfFontAtSize()

> **heightOfFontAtSize**(`size`, `options`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:82](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L82)

#### Parameters

##### size

`number`

##### options

###### descender?

`boolean`

#### Returns

`number`

***

### isCFF()

> `protected` **isCFF**(): `boolean`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:128](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L128)

#### Returns

`boolean`

***

### serializeFont()

> `protected` **serializeFont**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:180](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L180)

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

***

### sizeOfFontAtHeight()

> **sizeOfFontAtHeight**(`height`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:95](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L95)

#### Parameters

##### height

`number`

#### Returns

`number`

***

### widthOfTextAtSize()

> **widthOfTextAtSize**(`text`, `size`): `Promise`\<`number`\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:70](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L70)

#### Parameters

##### text

`string`

##### size

`number`

#### Returns

`Promise`\<`number`\>

***

### for()

> `static` **for**(`fontkit`, `fontData`, `customName?`, `fontFeatures?`): `Promise`\<`CustomFontEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:17](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/custom-font-embedder.ts#L17)

#### Parameters

##### fontkit

[`Fontkit`](../wiki/@chr33s.pdf-fontkit..Interface.Fontkit)

##### fontData

`Uint8Array`

##### customName?

`string`

##### fontFeatures?

[`TypeFeatures`](../wiki/@chr33s.pdf-fontkit..Interface.TypeFeatures)

#### Returns

`Promise`\<`CustomFontEmbedder`\>
