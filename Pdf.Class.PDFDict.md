[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFDict

# Class: PDFDict

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L16)

## Extends

- [`PDFObject`](../wiki/Pdf.Class.PDFObject)

## Extended by

- [`PDFCatalog`](../wiki/Pdf.Class.PDFCatalog)
- [`PDFPageLeaf`](../wiki/Pdf.Class.PDFPageLeaf)
- [`PDFPageTree`](../wiki/Pdf.Class.PDFPageTree)

## Constructors

### Constructor

> `protected` **new PDFDict**(`map`, `context`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L27)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFDict`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`constructor`](../wiki/Pdf.Class.PDFObject#constructor)

## Properties

### context

> `readonly` **context**: [`PDFContext`](../wiki/Pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L21)

***

### suppressEncryption

> **suppressEncryption**: `boolean` = `false`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L25)

## Methods

### asMap()

> **asMap**(): `Map`\<[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\>

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:152](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L152)

#### Returns

`Map`\<[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\>

***

### clone()

> **clone**(`context?`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:166](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L166)

#### Parameters

##### context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFDict`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`clone`](../wiki/Pdf.Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:197](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L197)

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

### delete()

> **delete**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:148](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L148)

#### Parameters

##### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

`boolean`

***

### entries()

> **entries**(): \[[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:41](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L41)

#### Returns

\[[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]

***

### get()

> **get**(`key`, `preservePDFNull`): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:49](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L49)

#### Parameters

##### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

##### preservePDFNull

`boolean` = `false`

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

***

### has()

> **has**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:60](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L60)

#### Parameters

##### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

`boolean`

***

### keys()

> **keys**(): [`PDFName`](../wiki/Pdf.Class.PDFName)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L33)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)[]

***

### lookup()

#### Call Signature

> **lookup**(`key`): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:108](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L108)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Call Signature

> **lookup**(`key`, `type`): [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:109](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L109)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFBool`](../wiki/Pdf.Class.PDFBool)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:110](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L110)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFBool`](../wiki/Pdf.Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool)

#### Call Signature

> **lookup**(`key`, `type`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:111](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L111)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* `PDFDict`

##### Returns

`PDFDict`

#### Call Signature

> **lookup**(`key`, `type`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:112](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L112)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:113](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L113)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Call Signature

> **lookup**(`key`, `type`): `PDFNull`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:114](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L114)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

`PDFNull`

##### Returns

`PDFNull`

#### Call Signature

> **lookup**(`key`, `type`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:115](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L115)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFStream`](../wiki/Pdf.Class.PDFStream)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:116](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L116)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:117](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L117)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:118](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L118)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

##### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:119](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L119)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:124](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L124)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* `PDFDict`

###### type2

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `PDFDict`

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`, `type3`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:125](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L125)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

###### type3

*typeof* [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray)

***

### lookupMaybe()

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L65)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFBool`](../wiki/Pdf.Class.PDFBool) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L66)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFBool`](../wiki/Pdf.Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): `PDFDict` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:67](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L67)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* `PDFDict`

##### Returns

`PDFDict` \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:68](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L68)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:69](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L69)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): `PDFNull` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:70](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L70)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

`PDFNull`

##### Returns

`PDFNull` \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:71](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L71)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L72)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:73](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L73)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:74](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L74)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

##### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:75](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L75)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `PDFDict` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L80)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* `PDFDict`

###### type2

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `PDFDict` \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`, `type3`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:85](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L85)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

###### type3

*typeof* [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### set()

> **set**(`key`, `value`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:45](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L45)

#### Parameters

##### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

##### value

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

`void`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:187](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L187)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`sizeInBytes`](../wiki/Pdf.Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:176](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L176)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/Pdf.Class.PDFObject).[`toString`](../wiki/Pdf.Class.PDFObject#tostring)

***

### uniqueKey()

> **uniqueKey**(`tag`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:157](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L157)

Generate a random key that doesn't exist in current key set

#### Parameters

##### tag

`string` = `""`

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### values()

> **values**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:37](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L37)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

***

### fromMapWithContext()

> `static` **fromMapWithContext**(`map`, `context`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L19)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFDict`

***

### withContext()

> `static` **withContext**(`context`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L17)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFDict`
