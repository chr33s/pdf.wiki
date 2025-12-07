[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFCrossRefSection

# Class: PDFCrossRefSection

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:15](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L15)

Entries should be added using the [[addEntry]] and [[addDeletedEntry]]
methods **in order of ascending object number**.

## Methods

### addDeletedEntry()

> **addDeletedEntry**(`ref`, `nextFreeObjectNumber`): `void`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:39](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L39)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### nextFreeObjectNumber

`number`

#### Returns

`void`

***

### addEntry()

> **addEntry**(`ref`, `offset`): `void`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:35](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L35)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### offset

`number`

#### Returns

`void`

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:77](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L77)

#### Parameters

##### buffer

`Uint8Array`

##### offset

`number`

#### Returns

`number`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:63](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L63)

#### Returns

`number`

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:43](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L43)

#### Returns

`string`

***

### create()

> `static` **create**(): `PDFCrossRefSection`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L16)

#### Returns

`PDFCrossRefSection`

***

### createEmpty()

> `static` **createEmpty**(): `PDFCrossRefSection`

Defined in: [packages/pdf/src/core/document/pdf-cross-ref-section.ts:23](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/document/pdf-cross-ref-section.ts#L23)

#### Returns

`PDFCrossRefSection`
