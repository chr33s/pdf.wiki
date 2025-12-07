[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFNumber

# Class: PDFNumber

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:5](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L5)

## Extends

- [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Methods

### asNumber()

> **asNumber**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:17](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L17)

#### Returns

`number`

***

### clone()

> **clone**(): `PDFNumber`

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:26](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L26)

#### Returns

`PDFNumber`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`clone`](../wiki/@chr33s.pdf..Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:38](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L38)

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

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:34](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L34)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:30](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L30)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`toString`](../wiki/@chr33s.pdf..Class.PDFObject#tostring)

***

### ~~value()~~

> **value**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L22)

#### Returns

`number`

#### Deprecated

in favor of [[PDFNumber.asNumber]]

***

### of()

> `static` **of**(`value`): `PDFNumber`

Defined in: [packages/pdf/src/core/objects/pdf-number.ts:6](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-number.ts#L6)

#### Parameters

##### value

`number`

#### Returns

`PDFNumber`
