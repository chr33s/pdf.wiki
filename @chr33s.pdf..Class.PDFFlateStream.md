[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFFlateStream

# Class: PDFFlateStream

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:8](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L8)

## Extends

- [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

## Extended by

- [`PDFContentStream`](../wiki/@chr33s.pdf..Class.PDFContentStream)
- [`PDFCrossRefStream`](../wiki/@chr33s.pdf..Class.PDFCrossRefStream)
- [`PDFObjectStream`](../wiki/@chr33s.pdf..Class.PDFObjectStream)

## Constructors

### Constructor

> **new PDFFlateStream**(`dict`, `encode`): `PDFFlateStream`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:13](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L13)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### encode

`boolean`

#### Returns

`PDFFlateStream`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`constructor`](../wiki/@chr33s.pdf..Class.PDFStream#constructor)

## Properties

### contents

> `protected` **contents**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:9](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L9)

***

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L10)

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`dict`](../wiki/@chr33s.pdf..Class.PDFStream#dict)

***

### encode

> `protected` `readonly` **encode**: `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L10)

## Methods

### clone()

> **clone**(`_context?`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:17](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L17)

#### Parameters

##### \_context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`clone`](../wiki/@chr33s.pdf..Class.PDFStream#clone)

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

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`copyBytesInto`](../wiki/@chr33s.pdf..Class.PDFStream#copybytesinto)

***

### getContents()

> **getContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:33](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L33)

#### Returns

`Uint8Array`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`getContents`](../wiki/@chr33s.pdf..Class.PDFStream#getcontents)

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:42](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L42)

#### Returns

`number`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`getContentsSize`](../wiki/@chr33s.pdf..Class.PDFStream#getcontentssize)

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:21](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L21)

#### Returns

`string`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`getContentsString`](../wiki/@chr33s.pdf..Class.PDFStream#getcontentsstring)

***

### getUnencodedContents()

> **getUnencodedContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:46](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L46)

#### Returns

`Uint8Array`

***

### init()

> **init**(): `Promise`\<`PDFFlateStream`\>

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:21](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L21)

#### Returns

`Promise`\<`PDFFlateStream`\>

***

### invalidate()

> **invalidate**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:55](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L55)

#### Returns

`void`

***

### isInitialized()

> **isInitialized**(): `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:29](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L29)

#### Returns

`boolean`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFStream#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`toString`](../wiki/@chr33s.pdf..Class.PDFStream#tostring)

***

### updateContents()

> **updateContents**(`contents`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-flate-stream.ts:50](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-flate-stream.ts#L50)

#### Parameters

##### contents

`Uint8Array`

#### Returns

`void`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`updateContents`](../wiki/@chr33s.pdf..Class.PDFStream#updatecontents)

***

### updateDict()

> **updateDict**(): `void`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:37](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-stream.ts#L37)

#### Returns

`void`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`updateDict`](../wiki/@chr33s.pdf..Class.PDFStream#updatedict)
