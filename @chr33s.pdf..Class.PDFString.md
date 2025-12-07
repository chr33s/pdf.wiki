[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFString

# Class: PDFString

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:14](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L14)

## Extends

- [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Methods

### asBytes()

> **asBytes**(): `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:37](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L37)

#### Returns

`Uint8Array`

***

### asString()

> **asString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:94](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L94)

#### Returns

`string`

***

### clone()

> **clone**(): `PDFString`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:98](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L98)

#### Returns

`PDFString`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`clone`](../wiki/@chr33s.pdf..Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:110](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L110)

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

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:87](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L87)

#### Returns

`Date`

***

### decodeText()

> **decodeText**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:81](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L81)

#### Returns

`string`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:106](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L106)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:102](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L102)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`toString`](../wiki/@chr33s.pdf..Class.PDFObject#tostring)

***

### fromDate()

> `static` **fromDate**(`date`): `PDFString`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:20](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L20)

#### Parameters

##### date

`Date`

#### Returns

`PDFString`

***

### of()

> `static` **of**(`value`): `PDFString`

Defined in: [packages/pdf/src/core/objects/pdf-string.ts:18](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-string.ts#L18)

#### Parameters

##### value

`string`

#### Returns

`PDFString`
