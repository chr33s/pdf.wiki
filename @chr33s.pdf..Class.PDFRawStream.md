[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFRawStream

# Class: PDFRawStream

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:7](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L7)

## Extends

- [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

## Properties

### contents

> **contents**: `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:11](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L11)

***

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L10)

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`dict`](../wiki/@chr33s.pdf..Class.PDFStream#dict)

***

### transform?

> `readonly` `optional` **transform**: `CipherTransform`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:12](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L12)

## Methods

### asUint8Array()

> **asUint8Array**(): `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:20](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L20)

#### Returns

`Uint8Array`

***

### clone()

> **clone**(`context?`): `PDFRawStream`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:24](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L24)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFRawStream`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`clone`](../wiki/@chr33s.pdf..Class.PDFStream#clone)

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

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`copyBytesInto`](../wiki/@chr33s.pdf..Class.PDFStream#copybytesinto)

***

### getContents()

> **getContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:32](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L32)

#### Returns

`Uint8Array`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`getContents`](../wiki/@chr33s.pdf..Class.PDFStream#getcontents)

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:36](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L36)

#### Returns

`number`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`getContentsSize`](../wiki/@chr33s.pdf..Class.PDFStream#getcontentssize)

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:28](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L28)

#### Returns

`string`

#### Overrides

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`getContentsString`](../wiki/@chr33s.pdf..Class.PDFStream#getcontentsstring)

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFStream#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`toString`](../wiki/@chr33s.pdf..Class.PDFStream#tostring)

***

### updateContents()

> **updateContents**(`contents`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:40](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L40)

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

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-stream.ts#L37)

#### Returns

`void`

#### Inherited from

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream).[`updateDict`](../wiki/@chr33s.pdf..Class.PDFStream#updatedict)

***

### of()

> `static` **of**(`dict`, `contents`, `transform?`): `PDFRawStream`

Defined in: [packages/pdf/src/core/objects/pdf-raw-stream.ts:8](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-raw-stream.ts#L8)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### contents

`Uint8Array`

##### transform?

`CipherTransform`

#### Returns

`PDFRawStream`
