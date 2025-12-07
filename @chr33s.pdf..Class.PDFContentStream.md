[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFContentStream

# Class: PDFContentStream

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:7](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L7)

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

> **clone**(`context?`): `PDFContentStream`

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:22](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L22)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFContentStream`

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

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L33)

#### Returns

`string`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getContentsString`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getcontentsstring)

***

### getUnencodedContents()

> **getUnencodedContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:41](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L41)

#### Returns

`Uint8Array`

#### Overrides

[`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream).[`getUnencodedContents`](../wiki/@chr33s.pdf..Class.PDFFlateStream#getunencodedcontents)

***

### getUnencodedContentsSize()

> **getUnencodedContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:51](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L51)

#### Returns

`number`

***

### init()

> **init**(): `Promise`\<`PDFContentStream`\>

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-flate-stream.ts#L21)

#### Returns

`Promise`\<`PDFContentStream`\>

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

### push()

> **push**(...`operators`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:18](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L18)

#### Parameters

##### operators

...[`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]

#### Returns

`void`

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

### of()

> `static` **of**(`dict`, `operators`, `encode`): `PDFContentStream`

Defined in: [packages/pdf/src/core/structures/pdf-content-stream.ts:8](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-content-stream.ts#L8)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### operators

[`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]

##### encode

`boolean` = `true`

#### Returns

`PDFContentStream`
