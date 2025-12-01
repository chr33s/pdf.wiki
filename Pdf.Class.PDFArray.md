[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFArray

# Class: PDFArray

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L16)

## Extends

- [`PDFObject`](../wiki/Pdf.Class.PDFObject)

## Methods

### asArray()

> **asArray**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:124](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L124)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

***

### asRectangle()

> **asRectangle**(): `object`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:108](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L108)

#### Returns

`object`

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### clone()

> **clone**(`context?`): `PDFArray`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:128](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L128)

#### Parameters

##### context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFArray`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`clone`](../wiki/Pdf.Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:154](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L154)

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

### get()

> **get**(`index`): [`PDFObject`](../wiki/Pdf.Class.PDFObject)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:53](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L53)

#### Parameters

##### index

`number`

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

***

### indexOf()

> **indexOf**(`object`): `number` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L40)

#### Parameters

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

`number` \| `undefined`

***

### insert()

> **insert**(`index`, `object`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L36)

#### Parameters

##### index

`number`

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

`void`

***

### lookup()

#### Call Signature

> **lookup**(`index`): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:82](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L82)

##### Parameters

###### index

`number`

##### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Call Signature

> **lookup**(`index`, `type`): `PDFArray`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:83](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L83)

##### Parameters

###### index

`number`

###### type

*typeof* `PDFArray`

##### Returns

`PDFArray`

#### Call Signature

> **lookup**(`index`, `type`): [`PDFBool`](../wiki/Pdf.Class.PDFBool)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:84](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L84)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFBool`](../wiki/Pdf.Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:85](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L85)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L86)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:87](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L87)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Call Signature

> **lookup**(`index`, `type`): `PDFNull`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:88](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L88)

##### Parameters

###### index

`number`

###### type

`PDFNull`

##### Returns

`PDFNull`

#### Call Signature

> **lookup**(`index`, `type`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:89](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L89)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFStream`](../wiki/Pdf.Class.PDFStream)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:90](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L90)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:91](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L91)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)

##### Returns

[`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:92](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L92)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Call Signature

> **lookup**(`index`, `type`): [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:93](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L93)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

##### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString)

#### Call Signature

> **lookup**(`index`, `type1`, `type2`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:94](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L94)

##### Parameters

###### index

`number`

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString)

***

### lookupMaybe()

#### Call Signature

> **lookupMaybe**(`index`, `type`): `PDFArray` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:57](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L57)

##### Parameters

###### index

`number`

###### type

*typeof* `PDFArray`

##### Returns

`PDFArray` \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFBool`](../wiki/Pdf.Class.PDFBool) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:58](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L58)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFBool`](../wiki/Pdf.Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:59](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L59)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:60](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L60)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:61](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L61)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): `PDFNull` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:62](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L62)

##### Parameters

###### index

`number`

###### type

`PDFNull`

##### Returns

`PDFNull` \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:63](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L63)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:64](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L64)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L65)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)

##### Returns

[`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L66)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type`): [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:67](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L67)

##### Parameters

###### index

`number`

###### type

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

##### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`index`, `type1`, `type2`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:68](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L68)

##### Parameters

###### index

`number`

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

***

### push()

> **push**(`object`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:32](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L32)

#### Parameters

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

`void`

***

### remove()

> **remove**(`index`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:45](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L45)

#### Parameters

##### index

`number`

#### Returns

`void`

***

### scalePDFNumbers()

> **scalePDFNumbers**(`x`, `y`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:168](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L168)

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### set()

> **set**(`idx`, `object`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:49](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L49)

#### Parameters

##### idx

`number`

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

`void`

***

### size()

> **size**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L28)

#### Returns

`number`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:146](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L146)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`sizeInBytes`](../wiki/Pdf.Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:136](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L136)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`toString`](../wiki/Pdf.Class.PDFObject#tostring)

***

### withContext()

> `static` **withContext**(`context`): `PDFArray`

Defined in: [packages/pdf/src/core/objects/pdf-array.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-array.ts#L17)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFArray`
