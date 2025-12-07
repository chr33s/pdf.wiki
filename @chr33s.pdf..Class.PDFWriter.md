[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFWriter

# Class: PDFWriter

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:25](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L25)

## Extended by

- [`PDFStreamWriter`](../wiki/@chr33s.pdf..Class.PDFStreamWriter)

## Constructors

### Constructor

> `protected` **new PDFWriter**(`context`, `objectsPerTick`): `PDFWriter`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:34](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L34)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### objectsPerTick

`number`

#### Returns

`PDFWriter`

## Properties

### context

> `protected` `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:29](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L29)

***

### objectsPerTick

> `protected` `readonly` **objectsPerTick**: `number`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:31](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L31)

## Methods

### computeBufferSize()

> `protected` **computeBufferSize**(): `Promise`\<`SerializationInfo`\>

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:114](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L114)

#### Returns

`Promise`\<`SerializationInfo`\>

***

### computeIndirectObjectSize()

> `protected` **computeIndirectObjectSize**(`__namedParameters`): `number`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:98](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L98)

#### Parameters

##### \_\_namedParameters

\[[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\]

#### Returns

`number`

***

### createTrailerDict()

> `protected` **createTrailerDict**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:104](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L104)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

***

### encrypt()

> `protected` **encrypt**(`ref`, `object`, `security`): `void`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:152](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L152)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### object

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

##### security

[`PDFSecurity`](../wiki/@chr33s.pdf..Class.PDFSecurity)

#### Returns

`void`

***

### serializeToBuffer()

> **serializeToBuffer**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:39](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L39)

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

***

### shouldWaitForTick()

> `protected` **shouldWaitForTick**(`n`): `boolean`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:161](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L161)

#### Parameters

##### n

`number`

#### Returns

`boolean`

***

### forContext()

> `static` **forContext**(`context`, `objectsPerTick`): `PDFWriter`

Defined in: [packages/pdf/src/core/writers/pdf-writer.ts:26](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/writers/pdf-writer.ts#L26)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### objectsPerTick

`number`

#### Returns

`PDFWriter`
