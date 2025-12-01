[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / JpegEmbedder

# Class: JpegEmbedder

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:32](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L32)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/foliojs/pdfkit/blob/a6af76467ce06bd6a2af4aa7271ccac9ff152a7d/lib/image/jpeg.js

## Properties

### bitsPerComponent

> `readonly` **bitsPerComponent**: `number`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:69](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L69)

***

### colorSpace

> `readonly` **colorSpace**: `ColorSpace`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L72)

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:70](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L70)

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:71](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L71)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/Pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:90](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L90)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/Pdf.Class.PDFRef)\>

***

### for()

> `static` **for**(`imageData`): `Promise`\<`JpegEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/jpeg-embedder.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/jpeg-embedder.ts#L33)

#### Parameters

##### imageData

`Uint8Array`

#### Returns

`Promise`\<`JpegEmbedder`\>
