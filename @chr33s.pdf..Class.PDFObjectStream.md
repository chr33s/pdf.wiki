[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFObjectStream

# Class: PDFObjectStream

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:12](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L12)

## Extends

- [`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream)

## Properties

### contents

> `protected` **contents**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L9)

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`contents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#contents)

***

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L10)

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`dict`](../wiki/@chr33s.pdf..Class.PDFFlateStream#dict)

***

### encode

> `protected` `readonly` **encode**: `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:10](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L10)

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`encode`](../wiki/@chr33s.pdf..Class.PDFFlateStream#encode)

## Methods

### clone()

> **clone**(`context?`): `PDFObjectStream`

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:36](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L36)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFObjectStream`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`clone`](../wiki/@chr33s.pdf..Class.PDFFlateStream#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:56](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L56)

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

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L33)

#### Returns

`Uint8Array`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontents)

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:42](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContentsSize`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontentssize)

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:44](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L44)

#### Returns

`string`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContentsString`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontentsstring)

***

### getObjectsCount()

> **getObjectsCount**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:32](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L32)

#### Returns

`number`

***

### getUnencodedContents()

> **getUnencodedContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:53](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L53)

#### Returns

`Uint8Array`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getUnencodedContents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getunencodedcontents)

***

### getUnencodedContentsSize()

> **getUnencodedContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:64](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L64)

#### Returns

`number`

***

### init()

> **init**(): `Promise`\<`PDFObjectStream`\>

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L21)

#### Returns

`Promise`\<`PDFObjectStream`\>

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`init`](../wiki/@chr33s.pdf..Class.PDFFlateStream#init)

***

### invalidate()

> **invalidate**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:55](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L55)

#### Returns

`void`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`invalidate`](../wiki/@chr33s.pdf..Class.PDFFlateStream#invalidate)

***

### isInitialized()

> **isInitialized**(): `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:29](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L29)

#### Returns

`boolean`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`isInitialized`](../wiki/@chr33s.pdf..Class.PDFFlateStream#isinitialized)

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFFlateStream#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`toString`](../wiki/@chr33s.pdf..Class.PDFFlateStream#tostring)

***

### updateContents()

> **updateContents**(`contents`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:50](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L50)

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

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L37)

#### Returns

`void`

#### Inherited from

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`updateDict`](../wiki/@chr33s.pdf..Class.PDFFlateStream#updatedict)

***

### withContextAndObjects()

> `static` **withContextAndObjects**(`context`, `objects`, `encode`): `PDFObjectStream`

Defined in: [packages/pdf/src/core/structures/pdf-object-stream.ts:13](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-object-stream.ts#L13)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### objects

`IndirectObject`[]

##### encode

`boolean` = `true`

#### Returns

`PDFObjectStream`
