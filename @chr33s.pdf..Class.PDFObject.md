[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFObject

# Class: PDFObject

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:4](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-object.ts#L4)

## Extended by

- [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)
- [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)
- [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)
- [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)
- [`PDFInvalidObject`](../wiki/@chr33s.pdf..Class.PDFInvalidObject)
- [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)
- [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)
- [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)
- [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)
- [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

## Constructors

### Constructor

> **new PDFObject**(): `PDFObject`

#### Returns

`PDFObject`

## Methods

### clone()

> **clone**(`_context?`): `PDFObject`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:5](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-object.ts#L5)

#### Parameters

##### \_context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFObject`

***

### copyBytesInto()

> **copyBytesInto**(`_buffer`, `_offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:17](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-object.ts#L17)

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

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:13](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-object.ts#L13)

#### Returns

`number`

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-object.ts:9](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-object.ts#L9)

#### Returns

`string`
