[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFObject

# Class: PDFObject

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:4](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-object.ts#L4)

## Extended by

- [`PDFArray`](../wiki/Pdf.Class.PDFArray)
- [`PDFBool`](../wiki/Pdf.Class.PDFBool)
- [`PDFDict`](../wiki/Pdf.Class.PDFDict)
- [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)
- [`PDFInvalidObject`](../wiki/Pdf.Class.PDFInvalidObject)
- [`PDFName`](../wiki/Pdf.Class.PDFName)
- [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)
- [`PDFRef`](../wiki/Pdf.Class.PDFRef)
- [`PDFStream`](../wiki/Pdf.Class.PDFStream)
- [`PDFString`](../wiki/Pdf.Class.PDFString)

## Constructors

### Constructor

> **new PDFObject**(): `PDFObject`

#### Returns

`PDFObject`

## Methods

### clone()

> **clone**(`_context?`): `PDFObject`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-object.ts#L5)

#### Parameters

##### \_context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFObject`

***

### copyBytesInto()

> **copyBytesInto**(`_buffer`, `_offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-object.ts#L17)

#### Parameters

##### \_buffer

`Uint8Array`

##### \_offset

`number`

#### Returns

`number`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-object.ts#L13)

#### Returns

`number`

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-object.ts#L9)

#### Returns

`string`
