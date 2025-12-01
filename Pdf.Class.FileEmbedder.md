[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / FileEmbedder

# Class: FileEmbedder

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/file-embedder.ts#L34)

## Properties

### fileName

> `readonly` **fileName**: `string`

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/file-embedder.ts#L40)

***

### options

> `readonly` **options**: `EmbeddedFileOptions`

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:41](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/file-embedder.ts#L41)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/Pdf.Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:49](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/file-embedder.ts#L49)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/Pdf.Class.PDFRef)\>

***

### getFileData()

> **getFileData**(): `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/file-embedder.ts#L80)

#### Returns

`Uint8Array`\<`ArrayBufferLike`\>

***

### for()

> `static` **for**(`bytes`, `fileName`, `options`): `FileEmbedder`

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:35](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/embedders/file-embedder.ts#L35)

#### Parameters

##### bytes

`Uint8Array`

##### fileName

`string`

##### options

`EmbeddedFileOptions` = `{}`

#### Returns

`FileEmbedder`
