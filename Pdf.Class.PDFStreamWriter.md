[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFStreamWriter

# Class: PDFStreamWriter

Defined in: [packages/pdf/src/core/writers/pdf-stream-writer.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-stream-writer.ts#L19)

## Extends

- [`PDFWriter`](../wiki/Pdf.Class.PDFWriter)

## Properties

### context

> `protected` `readonly` **context**: [`PDFContext`](../wiki/Pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L29)

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`context`](../wiki/Pdf.Class.PDFWriter#context)

***

### objectsPerTick

> `protected` `readonly` **objectsPerTick**: `number`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:31](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L31)

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`objectsPerTick`](../wiki/Pdf.Class.PDFWriter#objectspertick)

## Methods

### computeBufferSize()

> `protected` **computeBufferSize**(): `Promise`\<\{ `header`: [`PDFHeader`](../wiki/Pdf.Class.PDFHeader); `indirectObjects`: \[[`PDFRef`](../wiki/Pdf.Class.PDFRef), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]; `size`: `number`; `trailer`: [`PDFTrailer`](../wiki/Pdf.Class.PDFTrailer); \}\>

Defined in: [packages/pdf/src/core/writers/pdf-stream-writer.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-stream-writer.ts#L42)

#### Returns

`Promise`\<\{ `header`: [`PDFHeader`](../wiki/Pdf.Class.PDFHeader); `indirectObjects`: \[[`PDFRef`](../wiki/Pdf.Class.PDFRef), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]; `size`: `number`; `trailer`: [`PDFTrailer`](../wiki/Pdf.Class.PDFTrailer); \}\>

#### Overrides

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`computeBufferSize`](../wiki/Pdf.Class.PDFWriter#computebuffersize)

***

### computeIndirectObjectSize()

> `protected` **computeIndirectObjectSize**(`__namedParameters`): `number`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:98](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L98)

#### Parameters

##### \_\_namedParameters

\[[`PDFRef`](../wiki/Pdf.Class.PDFRef), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\]

#### Returns

`number`

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`computeIndirectObjectSize`](../wiki/Pdf.Class.PDFWriter#computeindirectobjectsize)

***

### createTrailerDict()

> `protected` **createTrailerDict**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:104](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L104)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`createTrailerDict`](../wiki/Pdf.Class.PDFWriter#createtrailerdict)

***

### encrypt()

> `protected` **encrypt**(`ref`, `object`, `security`): `void`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:152](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L152)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

##### security

[`PDFSecurity`](../wiki/Pdf.Class.PDFSecurity)

#### Returns

`void`

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`encrypt`](../wiki/Pdf.Class.PDFWriter#encrypt)

***

### serializeToBuffer()

> **serializeToBuffer**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:39](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L39)

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`serializeToBuffer`](../wiki/Pdf.Class.PDFWriter#serializetobuffer)

***

### shouldWaitForTick()

> `protected` **shouldWaitForTick**(`n`): `boolean`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:161](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-writer.ts#L161)

#### Parameters

##### n

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`shouldWaitForTick`](../wiki/Pdf.Class.PDFWriter#shouldwaitfortick)

***

### forContext()

> `static` **forContext**(`context`, `objectsPerTick`, `encodeStreams`, `objectsPerStream`): `PDFStreamWriter`

Defined in: [packages/pdf/src/core/writers/pdf-stream-writer.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/writers/pdf-stream-writer.ts#L20)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### objectsPerTick

`number`

##### encodeStreams

`boolean` = `true`

##### objectsPerStream

`number` = `50`

#### Returns

`PDFStreamWriter`

#### Overrides

[`PDFWriter`](../wiki/Pdf.Class.PDFWriter).[`forContext`](../wiki/Pdf.Class.PDFWriter#forcontext)
