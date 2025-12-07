[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PngEmbedder

# Class: PngEmbedder

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L10)

A note of thanks to the developers of https://github.com/foliojs/pdfkit, as
this class borrows from:
  https://github.com/devongovett/pdfkit/blob/e71edab0dd4657b5a767804ba86c94c58d01fbca/lib/image/png.coffee

## Properties

### bitsPerComponent

> `readonly` **bitsPerComponent**: `number`

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:16](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L16)

***

### colorSpace

> `readonly` **colorSpace**: `"DeviceRGB"`

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:19](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L19)

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:17](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L17)

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:18](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L18)

## Methods

### embedIntoContext()

> **embedIntoContext**(`context`, `ref?`): `Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:31](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L31)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`Promise`\<[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\>

***

### for()

> `static` **for**(`imageData`): `Promise`\<`PngEmbedder`\>

Defined in: [packages/pdf/src/core/embedders/png-embedder.ts:11](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/png-embedder.ts#L11)

#### Parameters

##### imageData

`Uint8Array`

#### Returns

`Promise`\<`PngEmbedder`\>
