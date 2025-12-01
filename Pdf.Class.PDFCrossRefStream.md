[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFCrossRefStream

# Class: PDFCrossRefStream

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:46](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L46)

Entries should be added using the [[addDeletedEntry]],
[[addUncompressedEntry]], and [[addCompressedEntry]] methods
**in order of ascending object number**.

## Extends

- [`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream)

## Properties

### contents

> `protected` **contents**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L9)

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`contents`](../wiki/Pdf.Class.PDFFlateStream#contents)

***

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L10)

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`dict`](../wiki/Pdf.Class.PDFFlateStream#dict)

***

### encode

> `protected` `readonly` **encode**: `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L10)

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`encode`](../wiki/Pdf.Class.PDFFlateStream#encode)

## Methods

### addCompressedEntry()

> **addCompressedEntry**(`ref`, `objectStreamRef`, `index`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:90](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L90)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### objectStreamRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### index

`number`

#### Returns

`void`

***

### addDeletedEntry()

> **addDeletedEntry**(`ref`, `nextFreeObjectNumber`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L72)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### nextFreeObjectNumber

`number`

#### Returns

`void`

***

### addUncompressedEntry()

> **addUncompressedEntry**(`ref`, `offset`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:81](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L81)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### offset

`number`

#### Returns

`void`

***

### clone()

> **clone**(`context?`): `PDFCrossRefStream`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L99)

#### Parameters

##### context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFCrossRefStream`

#### Overrides

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`clone`](../wiki/Pdf.Class.PDFFlateStream#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L56)

#### Parameters

##### buffer

`Uint8Array`

##### offset

`number`

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`copyBytesInto`](../wiki/Pdf.Class.PDFFlateStream#copybytesinto)

***

### getContents()

> **getContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L33)

#### Returns

`Uint8Array`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`getContents`](../wiki/Pdf.Class.PDFFlateStream#getcontents)

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`getContentsSize`](../wiki/Pdf.Class.PDFFlateStream#getcontentssize)

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:104](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L104)

#### Returns

`string`

#### Overrides

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`getContentsString`](../wiki/Pdf.Class.PDFFlateStream#getcontentsstring)

***

### getUnencodedContents()

> **getUnencodedContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:130](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L130)

#### Returns

`Uint8Array`

#### Overrides

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`getUnencodedContents`](../wiki/Pdf.Class.PDFFlateStream#getunencodedcontents)

***

### getUnencodedContentsSize()

> **getUnencodedContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:157](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L157)

#### Returns

`number`

***

### init()

> **init**(): `Promise`\<`PDFCrossRefStream`\>

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L21)

#### Returns

`Promise`\<`PDFCrossRefStream`\>

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`init`](../wiki/Pdf.Class.PDFFlateStream#init)

***

### invalidate()

> **invalidate**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:55](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L55)

#### Returns

`void`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`invalidate`](../wiki/Pdf.Class.PDFFlateStream#invalidate)

***

### isInitialized()

> **isInitialized**(): `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L29)

#### Returns

`boolean`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`isInitialized`](../wiki/Pdf.Class.PDFFlateStream#isinitialized)

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`sizeInBytes`](../wiki/Pdf.Class.PDFFlateStream#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`toString`](../wiki/Pdf.Class.PDFFlateStream#tostring)

***

### updateContents()

> **updateContents**(`contents`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-flate-stream.ts#L50)

#### Parameters

##### contents

`Uint8Array`

#### Returns

`void`

#### Inherited from

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`updateContents`](../wiki/Pdf.Class.PDFFlateStream#updatecontents)

***

### updateDict()

> **updateDict**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:163](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L163)

#### Returns

`void`

#### Overrides

[`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream).[`updateDict`](../wiki/Pdf.Class.PDFFlateStream#updatedict)

***

### create()

> `static` **create**(`dict`, `encode`): `PDFCrossRefStream`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:47](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L47)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### encode

`boolean` = `true`

#### Returns

`PDFCrossRefStream`

***

### of()

> `static` **of**(`dict`, `entries`, `encode`): `PDFCrossRefStream`

Defined in: [packages/pdf/src/core/structures/pdf-cross-ref-stream.ts:53](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-cross-ref-stream.ts#L53)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### entries

`Entry`[]

##### encode

`boolean` = `true`

#### Returns

`PDFCrossRefStream`
