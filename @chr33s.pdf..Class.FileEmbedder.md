[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / FileEmbedder

# Class: FileEmbedder

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:34](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/file-embedder.ts#L34)

## Properties

### fileName

> `readonly` **fileName**: `string`

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:40](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/file-embedder.ts#L40)

***

### options

> `readonly` **options**: `EmbeddedFileOptions`

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:41](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/file-embedder.ts#L41)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:49](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/file-embedder.ts#L49)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### getFileData()

> **getFileData**(): `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:80](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/file-embedder.ts#L80)

#### Returns

`Uint8Array`\<`ArrayBufferLike`\>

***

### for()

> `static` **for**(`bytes`, `fileName`, `options`): `FileEmbedder`

Defined in: [packages/pdf/src/core/embedders/file-embedder.ts:35](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/embedders/file-embedder.ts#L35)

#### Parameters

##### bytes

`Uint8Array`

##### fileName

`string`

##### options

`EmbeddedFileOptions` = `{}`

#### Returns

`FileEmbedder`
