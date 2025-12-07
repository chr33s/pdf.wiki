[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / JpegEmbedder

# Class: JpegEmbedder

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:32](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L32)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/foliojs/pdfkit/blob/a6af76467ce06bd6a2af4aa7271ccac9ff152a7d/lib/image/jpeg.js

## Properties

### bitsPerComponent

> `readonly` **bitsPerComponent**: `number`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:69](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L69)

***

### colorSpace

> `readonly` **colorSpace**: `ColorSpace`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:72](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L72)

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:70](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L70)

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:71](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L71)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:90](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L90)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### for()

> `static` **for**(`imageData`): `Promise`\<`JpegEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:33](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/jpeg-embedder.ts#L33)

#### Parameters

##### imageData

`Uint8Array`

#### Returns

`Promise`\<`JpegEmbedder`\>
