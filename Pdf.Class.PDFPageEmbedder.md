[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFPageEmbedder

# Class: PDFPageEmbedder

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:64](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L64)

## Properties

### boundingBox

> `readonly` **boundingBox**: [`PageBoundingBox`](../wiki/Pdf.Interface.PageBoundingBox)

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:75](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L75)

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:74](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L74)

***

### transformationMatrix

> `readonly` **transformationMatrix**: [`TransformationMatrix`](../wiki/Pdf.TypeAlias.TransformationMatrix)

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:76](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L76)

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:73](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L73)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/Pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:95](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L95)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/Pdf.Class.PDFRef)\>

***

### for()

> `static` **for**(`page`, `boundingBox?`, `transformationMatrix?`): `Promise`\<`PDFPageEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L65)

#### Parameters

##### page

[`PDFPageLeaf`](../wiki/Pdf.Class.PDFPageLeaf)

##### boundingBox?

[`PageBoundingBox`](../wiki/Pdf.Interface.PageBoundingBox)

##### transformationMatrix?

[`TransformationMatrix`](../wiki/Pdf.TypeAlias.TransformationMatrix)

#### Returns

`Promise`\<`PDFPageEmbedder`\>
