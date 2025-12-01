[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / CustomFontSubsetEmbedder

# Class: CustomFontSubsetEmbedder

Defined in: [packages/pdf/src/core/embedders/custom-font-subset-embedder.ts:12](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-subset-embedder.ts#L12)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/devongovett/pdfkit/blob/e71edab0dd4657b5a767804ba86c94c58d01fbca/lib/image/jpeg.coffee

## Extends

- [`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder)

## Properties

### baseFontName

> `protected` **baseFontName**: `string`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:34](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L34)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`baseFontName`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#basefontname)

***

### customName

> `readonly` **customName**: `string` \| `undefined`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:31](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L31)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`customName`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#customname)

***

### font

> `readonly` **font**: [`Font`](../wiki/@chr33s.fontkit.Interface.Font)

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:27](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L27)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`font`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#font)

***

### fontData

> `readonly` **fontData**: `Uint8Array`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:29](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L29)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`fontData`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#fontdata)

***

### fontFeatures

> `readonly` **fontFeatures**: [`TypeFeatures`](../wiki/@chr33s.fontkit.Interface.TypeFeatures) \| `undefined`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:32](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L32)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`fontFeatures`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#fontfeatures)

***

### fontName

> `readonly` **fontName**: `string`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:30](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L30)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`fontName`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#fontname)

***

### glyphCache

> `protected` **glyphCache**: [`Cache`](../wiki/@chr33s.pdf.Class.Cache)\<[`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)[]\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:35](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L35)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`glyphCache`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#glyphcache)

***

### scale

> `readonly` **scale**: `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:28](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L28)

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`scale`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#scale)

## Methods

### computeWidths()

> `protected` **computeWidths**(): (`number` \| `number`[])[]

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:195](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L195)

#### Returns

(`number` \| `number`[])[]

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`computeWidths`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#computewidths)

***

### embedCIDFontDict()

> `protected` **embedCIDFontDict**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:126](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L126)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`embedCIDFontDict`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#embedcidfontdict)

***

### embedFontDescriptor()

> `protected` **embedFontDescriptor**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:146](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L146)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`embedFontDescriptor`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#embedfontdescriptor)

***

### embedFontDict()

> `protected` **embedFontDict**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:101](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L101)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`embedFontDict`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#embedfontdict)

***

### embedFontStream()

> `protected` **embedFontStream**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:178](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L178)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`embedFontStream`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#embedfontstream)

***

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:96](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L96)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`embedIntoContext`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#embedintocontext)

***

### embedUnicodeCmap()

> `protected` **embedUnicodeCmap**(`context`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:185](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L185)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)\>

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`embedUnicodeCmap`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#embedunicodecmap)

***

### encodeText()

> **encodeText**(`text`): [`PDFHexString`](../wiki/@chr33s.pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/embedders/custom-font-subset-embedder.ts:41](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-subset-embedder.ts#L41)

Encode the JavaScript string into this font. (JavaScript encodes strings in
Unicode, but embedded fonts use their own custom encodings)

#### Parameters

##### text

`string`

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf.Class.PDFHexString)

#### Overrides

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`encodeText`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#encodetext)

***

### glyphId()

> `protected` **glyphId**(`glyph?`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-subset-embedder.ts:63](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-subset-embedder.ts#L63)

#### Parameters

##### glyph?

[`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)

#### Returns

`number`

#### Overrides

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`glyphId`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#glyphid)

***

### heightOfFontAtSize()

> **heightOfFontAtSize**(`size`, `options`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:76](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L76)

#### Parameters

##### size

`number`

##### options

###### descender?

`boolean`

#### Returns

`number`

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`heightOfFontAtSize`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#heightoffontatsize)

***

### isCFF()

> `protected` **isCFF**(): `boolean`

Defined in: [packages/pdf/src/core/embedders/custom-font-subset-embedder.ts:59](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-subset-embedder.ts#L59)

#### Returns

`boolean`

#### Overrides

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`isCFF`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#iscff)

***

### serializeFont()

> `protected` **serializeFont**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [packages/pdf/src/core/embedders/custom-font-subset-embedder.ts:67](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-subset-embedder.ts#L67)

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

#### Overrides

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`serializeFont`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#serializefont)

***

### sizeOfFontAtHeight()

> **sizeOfFontAtHeight**(`height`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:89](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L89)

#### Parameters

##### height

`number`

#### Returns

`number`

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`sizeOfFontAtHeight`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#sizeoffontatheight)

***

### widthOfTextAtSize()

> **widthOfTextAtSize**(`text`, `size`): `number`

Defined in: [packages/pdf/src/core/embedders/custom-font-embedder.ts:66](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-embedder.ts#L66)

#### Parameters

##### text

`string`

##### size

`number`

#### Returns

`number`

#### Inherited from

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`widthOfTextAtSize`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#widthoftextatsize)

***

### for()

> `static` **for**(`fontkit`, `fontData`, `customFontName?`, `fontFeatures?`): `Promise`\<`CustomFontSubsetEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/custom-font-subset-embedder.ts:13](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/core/embedders/custom-font-subset-embedder.ts#L13)

#### Parameters

##### fontkit

[`Fontkit`](../wiki/@chr33s.fontkit.Interface.Fontkit)

##### fontData

`Uint8Array`

##### customFontName?

`string`

##### fontFeatures?

[`TypeFeatures`](../wiki/@chr33s.fontkit.Interface.TypeFeatures)

#### Returns

`Promise`\<`CustomFontSubsetEmbedder`\>

#### Overrides

[`CustomFontEmbedder`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder).[`for`](../wiki/@chr33s.pdf.Class.CustomFontEmbedder#for)
