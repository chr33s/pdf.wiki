[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFCrossRefStream

# Class: PDFCrossRefStream

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:46](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L46)

Entries should be added using the [[addDeletedEntry]],
[[addUncompressedEntry]], and [[addCompressedEntry]] methods
**in order of ascending object number**.

## Extends

- [`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream)

## Properties

### contents

> `protected` **contents**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:9](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L9)

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`contents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#contents)

***

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L10)

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`dict`](../wiki/@chr33s.pdf..Class.PDFFlateStream#dict)

***

### encode

> `protected` `readonly` **encode**: `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L10)

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`encode`](../wiki/@chr33s.pdf..Class.PDFFlateStream#encode)

## Methods

### addCompressedEntry()

> **addCompressedEntry**(`ref`, `objectStreamRef`, `index`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:90](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L90)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### objectStreamRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### index

`number`

#### Returns

`void`

***

### addDeletedEntry()

> **addDeletedEntry**(`ref`, `nextFreeObjectNumber`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:72](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L72)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### nextFreeObjectNumber

`number`

#### Returns

`void`

***

### addUncompressedEntry()

> **addUncompressedEntry**(`ref`, `offset`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:81](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L81)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### offset

`number`

#### Returns

`void`

***

### clone()

> **clone**(`context?`): `PDFCrossRefStream`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:99](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L99)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFCrossRefStream`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`clone`](../wiki/@chr33s.pdf..Class.PDFFlateStream#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:56](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L56)

#### Parameters

##### buffer

`Uint8Array`

##### offset

`number`

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`copyBytesInto`](../wiki/@chr33s.pdf..Class.PDFFlateStream#copybytesinto)

***

### getContents()

> **getContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:33](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L33)

#### Returns

`Uint8Array`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontents)

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:42](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContentsSize`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontentssize)

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:104](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L104)

#### Returns

`string`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContentsString`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontentsstring)

***

### getUnencodedContents()

> **getUnencodedContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:130](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L130)

#### Returns

`Uint8Array`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getUnencodedContents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getunencodedcontents)

***

### getUnencodedContentsSize()

> **getUnencodedContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:157](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L157)

#### Returns

`number`

***

### init()

> **init**(): `Promise`\<`PDFCrossRefStream`\>

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:21](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L21)

#### Returns

`Promise`\<`PDFCrossRefStream`\>

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`init`](../wiki/@chr33s.pdf..Class.PDFFlateStream#init)

***

### invalidate()

> **invalidate**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:55](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L55)

#### Returns

`void`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`invalidate`](../wiki/@chr33s.pdf..Class.PDFFlateStream#invalidate)

***

### isInitialized()

> **isInitialized**(): `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:29](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L29)

#### Returns

`boolean`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`isInitialized`](../wiki/@chr33s.pdf..Class.PDFFlateStream#isinitialized)

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFFlateStream#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`toString`](../wiki/@chr33s.pdf..Class.PDFFlateStream#tostring)

***

### updateContents()

> **updateContents**(`contents`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:50](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L50)

#### Parameters

##### contents

`Uint8Array`

#### Returns

`void`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`updateContents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#updatecontents)

***

### updateDict()

> **updateDict**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:163](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L163)

#### Returns

`void`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`updateDict`](../wiki/@chr33s.pdf..Class.PDFFlateStream#updatedict)

***

### create()

> `static` **create**(`dict`, `encode`): `PDFCrossRefStream`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:47](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L47)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### encode

`boolean` = `true`

#### Returns

`PDFCrossRefStream`

***

### of()

> `static` **of**(`dict`, `entries`, `encode`): `PDFCrossRefStream`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:53](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L53)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### entries

`Entry`[]

##### encode

`boolean` = `true`

#### Returns

`PDFCrossRefStream`
