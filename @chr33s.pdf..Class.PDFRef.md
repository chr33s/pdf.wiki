[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFRef

# Class: PDFRef

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:8](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L8)

## Extends

- [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Properties

### generationNumber

> `readonly` **generationNumber**: `number`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:22](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L22)

***

### objectNumber

> `readonly` **objectNumber**: `number`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L21)

***

### tag

> `readonly` **tag**: `string`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:23](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L23)

## Methods

### clone()

> **clone**(): `PDFRef`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L33)

#### Returns

`PDFRef`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`clone`](../wiki/@chr33s.pdf..Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:45](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L45)

#### Parameters

##### buffer

`Uint8Array`

##### offset

`number`

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`copyBytesInto`](../wiki/@chr33s.pdf..Class.PDFObject#copybytesinto)

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:41](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L41)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L37)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`toString`](../wiki/@chr33s.pdf..Class.PDFObject#tostring)

***

### of()

> `static` **of**(`objectNumber`, `generationNumber`): `PDFRef`

Defined in: [packages/pdf/src/core/objects/pdf-ref.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-ref.ts#L9)

#### Parameters

##### objectNumber

`number`

##### generationNumber

`number` = `0`

#### Returns

`PDFRef`
