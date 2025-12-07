[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFHeader

# Class: PDFHeader

Defined in: [packages/pdf/src/core/document/pdf-header.ts:4](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/document/pdf-header.ts#L4)

## Methods

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/document/pdf-header.ts:28](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/document/pdf-header.ts#L28)

#### Parameters

##### buffer

`Uint8Array`

##### offset

`number`

#### Returns

`number`

***

### getVersionString()

> **getVersionString**(): `string`

Defined in: [packages/pdf/src/core/document/pdf-header.ts:15](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/document/pdf-header.ts#L15)

#### Returns

`string`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/document/pdf-header.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/document/pdf-header.ts#L24)

#### Returns

`number`

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/document/pdf-header.ts:19](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/document/pdf-header.ts#L19)

#### Returns

`string`

***

### forVersion()

> `static` **forVersion**(`major`, `minor`): `PDFHeader`

Defined in: [packages/pdf/src/core/document/pdf-header.ts:5](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/document/pdf-header.ts#L5)

#### Parameters

##### major

`number`

##### minor

`number`

#### Returns

`PDFHeader`
