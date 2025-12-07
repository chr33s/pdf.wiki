[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFStreamWriter

# Class: PDFStreamWriter

Defined in: [packages/pdf/src/core/writers/pdf-stream-writer.ts:19](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-stream-writer.ts#L19)

## Extends

- [`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter)

## Properties

### context

> `protected` `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L29)

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`context`](../wiki/@chr33s.pdf..Class.PDFWriter#context)

***

### objectsPerTick

> `protected` `readonly` **objectsPerTick**: `number`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:31](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L31)

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`objectsPerTick`](../wiki/@chr33s.pdf..Class.PDFWriter#objectspertick)

## Methods

### computeBufferSize()

> `protected` **computeBufferSize**(): `Promise`\<\{ `header`: [`PDFHeader`](../wiki/@chr33s.pdf..Class.PDFHeader); `indirectObjects`: \[[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]; `size`: `number`; `trailer`: [`PDFTrailer`](../wiki/@chr33s.pdf..Class.PDFTrailer); \}\>

Defined in: [packages/pdf/src/core/writers/pdf-stream-writer.ts:42](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-stream-writer.ts#L42)

#### Returns

`Promise`\<\{ `header`: [`PDFHeader`](../wiki/@chr33s.pdf..Class.PDFHeader); `indirectObjects`: \[[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]; `size`: `number`; `trailer`: [`PDFTrailer`](../wiki/@chr33s.pdf..Class.PDFTrailer); \}\>

#### Overrides

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`computeBufferSize`](../wiki/@chr33s.pdf..Class.PDFWriter#computebuffersize)

***

### computeIndirectObjectSize()

> `protected` **computeIndirectObjectSize**(`__namedParameters`): `number`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:98](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L98)

#### Parameters

##### \_\_namedParameters

\[[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\]

#### Returns

`number`

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`computeIndirectObjectSize`](../wiki/@chr33s.pdf..Class.PDFWriter#computeindirectobjectsize)

***

### createTrailerDict()

> `protected` **createTrailerDict**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:104](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L104)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`createTrailerDict`](../wiki/@chr33s.pdf..Class.PDFWriter#createtrailerdict)

***

### encrypt()

> `protected` **encrypt**(`ref`, `object`, `security`): `void`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:152](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L152)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### object

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

##### security

[`PDFSecurity`](../wiki/@chr33s.pdf..Class.PDFSecurity)

#### Returns

`void`

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`encrypt`](../wiki/@chr33s.pdf..Class.PDFWriter#encrypt)

***

### serializeToBuffer()

> **serializeToBuffer**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:39](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L39)

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`serializeToBuffer`](../wiki/@chr33s.pdf..Class.PDFWriter#serializetobuffer)

***

### shouldWaitForTick()

> `protected` **shouldWaitForTick**(`n`): `boolean`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:161](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-writer.ts#L161)

#### Parameters

##### n

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`shouldWaitForTick`](../wiki/@chr33s.pdf..Class.PDFWriter#shouldwaitfortick)

***

### forContext()

> `static` **forContext**(`context`, `objectsPerTick`, `encodeStreams`, `objectsPerStream`): `PDFStreamWriter`

Defined in: [packages/pdf/src/core/writers/pdf-stream-writer.ts:20](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/writers/pdf-stream-writer.ts#L20)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### objectsPerTick

`number`

##### encodeStreams

`boolean` = `true`

##### objectsPerStream

`number` = `50`

#### Returns

`PDFStreamWriter`

#### Overrides

[`PDFWriter`](../wiki/@chr33s.pdf..Class.PDFWriter).[`forContext`](../wiki/@chr33s.pdf..Class.PDFWriter#forcontext)
