[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / StandardFontEmbedder

# Class: StandardFontEmbedder

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:18](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L18)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/foliojs/pdfkit/blob/f91bdd61c164a72ea06be1a43dc0a412afc3925f/lib/font/afm.coffee

## Properties

### customName

> `readonly` **customName**: `string` \| `undefined`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:25](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L25)

***

### encoding

> `readonly` **encoding**: `Encoding`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:23](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L23)

***

### font

> `readonly` **font**: `Font`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:22](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L22)

***

### fontName

> `readonly` **fontName**: `string`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:24](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L24)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:85](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L85)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

***

### encodeText()

> **encodeText**(`text`): [`PDFHexString`](../wiki/@chr33s.pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:44](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L44)

Encode the JavaScript string into this font. (JavaScript encodes strings in
Unicode, but standard fonts use either WinAnsi, ZapfDingbats, or Symbol
encodings)

#### Parameters

##### text

`string`

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf.Class.PDFHexString)

***

### heightOfFontAtSize()

> **heightOfFontAtSize**(`size`, `options`): `number`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:65](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L65)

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

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:78](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L78)

#### Parameters

##### height

`number`

#### Returns

`number`

***

### widthOfTextAtSize()

> **widthOfTextAtSize**(`text`, `size`): `number`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:50](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L50)

#### Parameters

##### text

`string`

##### size

`number`

#### Returns

`number`

***

### for()

> `static` **for**(`fontName`, `customName?`): `StandardFontEmbedder`

Defined in: [packages/pdf/src/core/embedders/standard-font-embedder.ts:19](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/standard-font-embedder.ts#L19)

#### Parameters

##### fontName

`FontName`

##### customName?

`string`

#### Returns

`StandardFontEmbedder`
