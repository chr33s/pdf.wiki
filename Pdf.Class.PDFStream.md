[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFStream

# Class: PDFStream

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L9)

## Extends

- [`PDFObject`](../wiki/Pdf.Class.PDFObject)

## Extended by

- [`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)
- [`PDFFlateStream`](../wiki/Pdf.Class.PDFFlateStream)

## Constructors

### Constructor

> **new PDFStream**(`dict`): `PDFStream`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L12)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`PDFStream`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`constructor`](../wiki/Pdf.Class.PDFObject#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L10)

## Methods

### clone()

> **clone**(`_context?`): `PDFStream`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L17)

#### Parameters

##### \_context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFStream`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`clone`](../wiki/Pdf.Class.PDFObject#clone)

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

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`copyBytesInto`](../wiki/Pdf.Class.PDFObject#copybytesinto)

***

### getContents()

> **getContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L25)

#### Returns

`Uint8Array`

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L29)

#### Returns

`number`

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L21)

#### Returns

`string`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`sizeInBytes`](../wiki/Pdf.Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`toString`](../wiki/Pdf.Class.PDFObject#tostring)

***

### updateContents()

> **updateContents**(`_contents`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L33)

#### Parameters

##### \_contents

`Uint8Array`

#### Returns

`void`

***

### updateDict()

> **updateDict**(): `void`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:37](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-stream.ts#L37)

#### Returns

`void`
