[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFPageEmbedder

# Class: PDFPageEmbedder

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:64](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L64)

## Properties

### boundingBox

> `readonly` **boundingBox**: [`PageBoundingBox`](../wiki/@chr33s.pdf..Interface.PageBoundingBox)

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:75](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L75)

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:74](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L74)

***

### transformationMatrix

> `readonly` **transformationMatrix**: [`TransformationMatrix`](../wiki/@chr33s.pdf..TypeAlias.TransformationMatrix)

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:76](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L76)

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:73](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L73)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:95](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L95)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### for()

> `static` **for**(`page`, `boundingBox?`, `transformationMatrix?`): `Promise`\<`PDFPageEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:65](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L65)

#### Parameters

##### page

[`PDFPageLeaf`](../wiki/@chr33s.pdf..Class.PDFPageLeaf)

##### boundingBox?

[`PageBoundingBox`](../wiki/@chr33s.pdf..Interface.PageBoundingBox)

##### transformationMatrix?

[`TransformationMatrix`](../wiki/@chr33s.pdf..TypeAlias.TransformationMatrix)

#### Returns

`Promise`\<`PDFPageEmbedder`\>
