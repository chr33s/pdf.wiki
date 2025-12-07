[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / StandardFontEmbedder

# Class: StandardFontEmbedder

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:24](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L24)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/foliojs/pdfkit/blob/f91bdd61c164a72ea06be1a43dc0a412afc3925f/lib/font/afm.coffee

## Properties

### customName

> `readonly` **customName**: `string` \| `undefined`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:40](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L40)

***

### encoding

> `readonly` **encoding**: `Encoding`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:38](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L38)

***

### font

> `readonly` **font**: `Font`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L37)

***

### fontName

> `readonly` **fontName**: `string`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:39](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L39)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:103](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L103)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

***

### encodeText()

> **encodeText**(`text`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:54](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L54)

Encode the JavaScript string into this font. (JavaScript encodes strings in
Unicode, but standard fonts use either WinAnsi, ZapfDingbats, or Symbol
encodings)

#### Parameters

##### text

`string`

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

***

### glyphsForString()

> **glyphsForString**(`text`): `Glyph`[]

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:60](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L60)

#### Parameters

##### text

`string`

#### Returns

`Glyph`[]

***

### heightOfFontAtSize()

> **heightOfFontAtSize**(`size`, `options`): `number`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:83](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L83)

#### Parameters

##### size

`number`

##### options

###### descender?

`boolean`

#### Returns

`number`

***

### sizeOfFontAtHeight()

> **sizeOfFontAtHeight**(`height`): `number`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:96](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L96)

#### Parameters

##### height

`number`

#### Returns

`number`

***

### widthOfGlyph()

> **widthOfGlyph**(`glyphName`): `number`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:64](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L64)

#### Parameters

##### glyphName

`string`

#### Returns

`number`

***

### widthOfTextAtSize()

> **widthOfTextAtSize**(`text`, `size`): `number`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:68](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L68)

#### Parameters

##### text

`string`

##### size

`number`

#### Returns

`number`

***

### for()

> `static` **for**(`fontName`, `customName?`): `Promise`\<`StandardFontEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:25](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/embedders/standard-font-embedder.ts#L25)

#### Parameters

##### fontName

`FontName`

##### customName?

`string`

#### Returns

`Promise`\<`StandardFontEmbedder`\>
