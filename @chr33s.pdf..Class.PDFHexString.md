[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFHexString

# Class: PDFHexString

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:15](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L15)

## Extends

- [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Constructors

### Constructor

> **new PDFHexString**(`value`): `PDFHexString`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L33)

#### Parameters

##### value

`string`

#### Returns

`PDFHexString`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`constructor`](../wiki/@chr33s.pdf..Class.PDFObject#constructor)

## Methods

### asBytes()

> **asBytes**(): `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:38](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L38)

#### Returns

`Uint8Array`

***

### asString()

> **asString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:73](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L73)

#### Returns

`string`

***

### clone()

> **clone**(): `PDFHexString`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:77](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L77)

#### Returns

`PDFHexString`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`clone`](../wiki/@chr33s.pdf..Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:89](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L89)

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

### decodeDate()

> **decodeDate**(): `Date`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:66](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L66)

#### Returns

`Date`

***

### decodeText()

> **decodeText**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:60](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L60)

#### Returns

`string`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:85](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L85)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:81](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L81)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`toString`](../wiki/@chr33s.pdf..Class.PDFObject#tostring)

***

### fromBytes()

> `static` **fromBytes**(`bytes`): `PDFHexString`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:29](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L29)

#### Parameters

##### bytes

`Uint8Array`

#### Returns

`PDFHexString`

***

### fromText()

> `static` **fromText**(`value`): `PDFHexString`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:18](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L18)

#### Parameters

##### value

`string`

#### Returns

`PDFHexString`

***

### of()

> `static` **of**(`value`): `PDFHexString`

Defined in: [packages/pdf/src/core/objects/pdf-hex-string.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-hex-string.ts#L16)

#### Parameters

##### value

`string`

#### Returns

`PDFHexString`
