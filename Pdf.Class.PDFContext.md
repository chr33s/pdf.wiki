[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFContext

# Class: PDFContext

Defined in: [packages/pdf/src/core/pdf-context.ts:46](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L46)

## Properties

### header

> **header**: [`PDFHeader`](../wiki/Pdf.Class.PDFHeader)

Defined in: [packages/pdf/src/core/pdf-context.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L51)

***

### isDecrypted

> **isDecrypted**: `boolean` = `true`

Defined in: [packages/pdf/src/core/pdf-context.ts:47](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L47)

***

### largestObjectNumber

> **largestObjectNumber**: `number`

Defined in: [packages/pdf/src/core/pdf-context.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L50)

***

### rng

> **rng**: `SimpleRNG`

Defined in: [packages/pdf/src/core/pdf-context.ts:58](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L58)

***

### security?

> `optional` **security**: [`PDFSecurity`](../wiki/Pdf.Class.PDFSecurity)

Defined in: [packages/pdf/src/core/pdf-context.ts:60](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L60)

***

### trailerInfo

> **trailerInfo**: `object`

Defined in: [packages/pdf/src/core/pdf-context.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L52)

#### Encrypt?

> `optional` **Encrypt**: [`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### ID?

> `optional` **ID**: [`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Info?

> `optional` **Info**: [`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Root?

> `optional` **Root**: [`PDFObject`](../wiki/Pdf.Class.PDFObject)

## Methods

### addRandomSuffix()

> **addRandomSuffix**(`prefix`, `suffixLength`): `string`

Defined in: [packages/pdf/src/core/pdf-context.ts:343](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L343)

#### Parameters

##### prefix

`string`

##### suffixLength

`number` = `4`

#### Returns

`string`

***

### assign()

> **assign**(`ref`, `object`): `void`

Defined in: [packages/pdf/src/core/pdf-context.ts:76](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L76)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

`void`

***

### contentStream()

> **contentStream**(`operators`, `dict`): [`PDFContentStream`](../wiki/Pdf.Class.PDFContentStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:295](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L295)

#### Parameters

##### operators

[`PDFOperator`](../wiki/Pdf.Class.PDFOperator)[]

##### dict

`LiteralObject` = `{}`

#### Returns

[`PDFContentStream`](../wiki/Pdf.Class.PDFContentStream)

***

### delete()

> **delete**(`ref`): `boolean`

Defined in: [packages/pdf/src/core/pdf-context.ts:94](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L94)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`boolean`

***

### enumerateIndirectObjects()

> **enumerateIndirectObjects**(): \[[`PDFRef`](../wiki/Pdf.Class.PDFRef), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]

Defined in: [packages/pdf/src/core/pdf-context.ts:180](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L180)

#### Returns

\[[`PDFRef`](../wiki/Pdf.Class.PDFRef), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]

***

### flateStream()

> **flateStream**(`contents`, `dict`): `Promise`\<[`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)\>

Defined in: [packages/pdf/src/core/pdf-context.ts:285](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L285)

#### Parameters

##### contents

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### dict

`LiteralObject` = `{}`

#### Returns

`Promise`\<[`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)\>

***

### formXObject()

> **formXObject**(`operators`, `dict`): [`PDFContentStream`](../wiki/Pdf.Class.PDFContentStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:299](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L299)

#### Parameters

##### operators

[`PDFOperator`](../wiki/Pdf.Class.PDFOperator)[]

##### dict

`LiteralObject` = `{}`

#### Returns

[`PDFContentStream`](../wiki/Pdf.Class.PDFContentStream)

***

### getLiteral()

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `LiteralArray`

Defined in: [packages/pdf/src/core/pdf-context.ts:231](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L231)

##### Parameters

###### obj

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

###### cfg?

`LiteralConfig`

##### Returns

`LiteralArray`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `boolean`

Defined in: [packages/pdf/src/core/pdf-context.ts:232](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L232)

##### Parameters

###### obj

[`PDFBool`](../wiki/Pdf.Class.PDFBool)

###### cfg?

`LiteralConfig`

##### Returns

`boolean`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `LiteralObject`

Defined in: [packages/pdf/src/core/pdf-context.ts:233](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L233)

##### Parameters

###### obj

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

###### cfg?

`LiteralConfig`

##### Returns

`LiteralObject`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `string` \| [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/pdf-context.ts:234](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L234)

##### Parameters

###### obj

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

###### cfg?

`LiteralConfig`

##### Returns

`string` \| [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `string`

Defined in: [packages/pdf/src/core/pdf-context.ts:235](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L235)

##### Parameters

###### obj

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### cfg?

`LiteralConfig`

##### Returns

`string`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `null`

Defined in: [packages/pdf/src/core/pdf-context.ts:236](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L236)

##### Parameters

###### obj

`PDFNull`

###### cfg?

`LiteralConfig`

##### Returns

`null`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `number`

Defined in: [packages/pdf/src/core/pdf-context.ts:237](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L237)

##### Parameters

###### obj

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

###### cfg?

`LiteralConfig`

##### Returns

`number`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `number` \| [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:238](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L238)

##### Parameters

###### obj

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

###### cfg?

`LiteralConfig`

##### Returns

`number` \| [`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `LiteralObject`

Defined in: [packages/pdf/src/core/pdf-context.ts:239](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L239)

##### Parameters

###### obj

[`PDFStream`](../wiki/Pdf.Class.PDFStream)

###### cfg?

`LiteralConfig`

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `LiteralObject`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `string` \| [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/pdf-context.ts:240](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L240)

##### Parameters

###### obj

[`PDFString`](../wiki/Pdf.Class.PDFString)

###### cfg?

`LiteralConfig`

##### Returns

`string` \| [`PDFString`](../wiki/Pdf.Class.PDFString)

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): [`PDFObject`](../wiki/Pdf.Class.PDFObject)

Defined in: [packages/pdf/src/core/pdf-context.ts:241](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L241)

##### Parameters

###### obj

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

###### cfg?

`LiteralConfig`

##### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

***

### getObjectRef()

> **getObjectRef**(`pdfObject`): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:168](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L168)

#### Parameters

##### pdfObject

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

***

### getPopGraphicsStateContentStream()

> **getPopGraphicsStateContentStream**(): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:332](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L332)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

***

### getPushGraphicsStateContentStream()

> **getPushGraphicsStateContentStream**(): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:315](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L315)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

***

### lookup()

#### Call Signature

> **lookup**(`ref`): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:134](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L134)

##### Parameters

###### ref

`LookupKey`

##### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/pdf-context.ts:135](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L135)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFBool`](../wiki/Pdf.Class.PDFBool)

Defined in: [packages/pdf/src/core/pdf-context.ts:136](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L136)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFBool`](../wiki/Pdf.Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/pdf-context.ts:137](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L137)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/pdf-context.ts:138](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L138)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/pdf-context.ts:139](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L139)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Call Signature

> **lookup**(`ref`, `type`): `PDFNull`

Defined in: [packages/pdf/src/core/pdf-context.ts:140](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L140)

##### Parameters

###### ref

`LookupKey`

###### type

`PDFNull`

##### Returns

`PDFNull`

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

Defined in: [packages/pdf/src/core/pdf-context.ts:141](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L141)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFStream`](../wiki/Pdf.Class.PDFStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:142](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L142)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:143](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L143)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/pdf-context.ts:144](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L144)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

##### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/pdf-context.ts:145](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L145)

##### Parameters

###### ref

`LookupKey`

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString)

***

### lookupMaybe()

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:98](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L98)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFBool`](../wiki/Pdf.Class.PDFBool) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L99)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFBool`](../wiki/Pdf.Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:100](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L100)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:101](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L101)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:102](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L102)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFName`](../wiki/Pdf.Class.PDFName)

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): `PDFNull` \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:103](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L103)

##### Parameters

###### ref

`LookupKey`

###### type

`PDFNull`

##### Returns

`PDFNull` \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:104](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L104)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:105](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L105)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:106](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L106)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:107](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L107)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

##### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:108](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L108)

##### Parameters

###### ref

`LookupKey`

###### type1

*typeof* [`PDFString`](../wiki/Pdf.Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

***

### nextRef()

> **nextRef**(): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:83](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L83)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

***

### obj()

#### Call Signature

> **obj**(`literal`): `PDFNull`

Defined in: [packages/pdf/src/core/pdf-context.ts:184](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L184)

##### Parameters

###### literal

`null` | `undefined`

##### Returns

`PDFNull`

#### Call Signature

> **obj**(`literal`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/pdf-context.ts:185](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L185)

##### Parameters

###### literal

`string`

##### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Call Signature

> **obj**(`literal`): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

Defined in: [packages/pdf/src/core/pdf-context.ts:186](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L186)

##### Parameters

###### literal

`number`

##### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### Call Signature

> **obj**(`literal`): [`PDFBool`](../wiki/Pdf.Class.PDFBool)

Defined in: [packages/pdf/src/core/pdf-context.ts:187](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L187)

##### Parameters

###### literal

`boolean`

##### Returns

[`PDFBool`](../wiki/Pdf.Class.PDFBool)

#### Call Signature

> **obj**(`literal`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/pdf-context.ts:188](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L188)

##### Parameters

###### literal

`LiteralObject`

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Call Signature

> **obj**(`literal`): [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/pdf-context.ts:189](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L189)

##### Parameters

###### literal

`LiteralArray`

##### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

***

### register()

> **register**(`object`): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:88](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L88)

#### Parameters

##### object

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

***

### stream()

> **stream**(`contents`, `dict`): [`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:281](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L281)

#### Parameters

##### contents

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### dict

`LiteralObject` = `{}`

#### Returns

[`PDFRawStream`](../wiki/Pdf.Class.PDFRawStream)

***

### create()

> `static` **create**(): `PDFContext`

Defined in: [packages/pdf/src/core/pdf-context.ts:48](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-context.ts#L48)

#### Returns

`PDFContext`
