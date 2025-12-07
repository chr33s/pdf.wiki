[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFContext

# Class: PDFContext

Defined in: [packages/pdf/src/core/pdf-context.ts:46](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L46)

## Properties

### header

> **header**: [`PDFHeader`](../wiki/@chr33s.pdf..Class.PDFHeader)

Defined in: [packages/pdf/src/core/pdf-context.ts:51](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L51)

***

### isDecrypted

> **isDecrypted**: `boolean` = `true`

Defined in: [packages/pdf/src/core/pdf-context.ts:47](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L47)

***

### largestObjectNumber

> **largestObjectNumber**: `number`

Defined in: [packages/pdf/src/core/pdf-context.ts:50](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L50)

***

### rng

> **rng**: `SimpleRNG`

Defined in: [packages/pdf/src/core/pdf-context.ts:58](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L58)

***

### security?

> `optional` **security**: [`PDFSecurity`](../wiki/@chr33s.pdf..Class.PDFSecurity)

Defined in: [packages/pdf/src/core/pdf-context.ts:60](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L60)

***

### trailerInfo

> **trailerInfo**: `object`

Defined in: [packages/pdf/src/core/pdf-context.ts:52](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L52)

#### Encrypt?

> `optional` **Encrypt**: [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### ID?

> `optional` **ID**: [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Info?

> `optional` **Info**: [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Root?

> `optional` **Root**: [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Methods

### addRandomSuffix()

> **addRandomSuffix**(`prefix`, `suffixLength`): `string`

Defined in: [packages/pdf/src/core/pdf-context.ts:337](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L337)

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

Defined in: [packages/pdf/src/core/pdf-context.ts:76](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L76)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### object

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Returns

`void`

***

### contentStream()

> **contentStream**(`operators`, `dict`): [`PDFContentStream`](../wiki/@chr33s.pdf..Class.PDFContentStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:289](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L289)

#### Parameters

##### operators

[`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]

##### dict

`LiteralObject` = `{}`

#### Returns

[`PDFContentStream`](../wiki/@chr33s.pdf..Class.PDFContentStream)

***

### delete()

> **delete**(`ref`): `boolean`

Defined in: [packages/pdf/src/core/pdf-context.ts:94](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L94)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`boolean`

***

### enumerateIndirectObjects()

> **enumerateIndirectObjects**(): \[[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

Defined in: [packages/pdf/src/core/pdf-context.ts:180](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L180)

#### Returns

\[[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

***

### flateStream()

> **flateStream**(`contents`, `dict`): `Promise`\<[`PDFRawStream`](../wiki/@chr33s.pdf..Class.PDFRawStream)\>

Defined in: [packages/pdf/src/core/pdf-context.ts:279](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L279)

#### Parameters

##### contents

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### dict

`LiteralObject` = `{}`

#### Returns

`Promise`\<[`PDFRawStream`](../wiki/@chr33s.pdf..Class.PDFRawStream)\>

***

### formXObject()

> **formXObject**(`operators`, `dict`): [`PDFContentStream`](../wiki/@chr33s.pdf..Class.PDFContentStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:293](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L293)

#### Parameters

##### operators

[`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]

##### dict

`LiteralObject` = `{}`

#### Returns

[`PDFContentStream`](../wiki/@chr33s.pdf..Class.PDFContentStream)

***

### getLiteral()

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `LiteralArray`

Defined in: [packages/pdf/src/core/pdf-context.ts:225](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L225)

##### Parameters

###### obj

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

###### cfg?

`LiteralConfig`

##### Returns

`LiteralArray`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `boolean`

Defined in: [packages/pdf/src/core/pdf-context.ts:226](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L226)

##### Parameters

###### obj

[`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

###### cfg?

`LiteralConfig`

##### Returns

`boolean`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `LiteralObject`

Defined in: [packages/pdf/src/core/pdf-context.ts:227](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L227)

##### Parameters

###### obj

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

###### cfg?

`LiteralConfig`

##### Returns

`LiteralObject`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `string` \| [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

Defined in: [packages/pdf/src/core/pdf-context.ts:228](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L228)

##### Parameters

###### obj

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

###### cfg?

`LiteralConfig`

##### Returns

`string` \| [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `string`

Defined in: [packages/pdf/src/core/pdf-context.ts:229](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L229)

##### Parameters

###### obj

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### cfg?

`LiteralConfig`

##### Returns

`string`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `null`

Defined in: [packages/pdf/src/core/pdf-context.ts:230](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L230)

##### Parameters

###### obj

`PDFNull`

###### cfg?

`LiteralConfig`

##### Returns

`null`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `number`

Defined in: [packages/pdf/src/core/pdf-context.ts:231](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L231)

##### Parameters

###### obj

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

###### cfg?

`LiteralConfig`

##### Returns

`number`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `number` \| [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:232](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L232)

##### Parameters

###### obj

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

###### cfg?

`LiteralConfig`

##### Returns

`number` \| [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `LiteralObject`

Defined in: [packages/pdf/src/core/pdf-context.ts:233](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L233)

##### Parameters

###### obj

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

###### cfg?

`LiteralConfig`

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `LiteralObject`

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): `string` \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

Defined in: [packages/pdf/src/core/pdf-context.ts:234](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L234)

##### Parameters

###### obj

[`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### cfg?

`LiteralConfig`

##### Returns

`string` \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

#### Call Signature

> **getLiteral**(`obj`, `cfg?`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

Defined in: [packages/pdf/src/core/pdf-context.ts:235](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L235)

##### Parameters

###### obj

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

###### cfg?

`LiteralConfig`

##### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

***

### getObjectRef()

> **getObjectRef**(`pdfObject`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:168](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L168)

#### Parameters

##### pdfObject

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

***

### getPopGraphicsStateContentStream()

> **getPopGraphicsStateContentStream**(): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:326](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L326)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

***

### getPushGraphicsStateContentStream()

> **getPushGraphicsStateContentStream**(): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:309](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L309)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

***

### lookup()

#### Call Signature

> **lookup**(`ref`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:134](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L134)

##### Parameters

###### ref

`LookupKey`

##### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/pdf-context.ts:135](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L135)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

Defined in: [packages/pdf/src/core/pdf-context.ts:136](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L136)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/pdf-context.ts:137](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L137)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

Defined in: [packages/pdf/src/core/pdf-context.ts:138](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L138)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/pdf-context.ts:139](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L139)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Call Signature

> **lookup**(`ref`, `type`): `PDFNull`

Defined in: [packages/pdf/src/core/pdf-context.ts:140](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L140)

##### Parameters

###### ref

`LookupKey`

###### type

`PDFNull`

##### Returns

`PDFNull`

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

Defined in: [packages/pdf/src/core/pdf-context.ts:141](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L141)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:142](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L142)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:143](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L143)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Call Signature

> **lookup**(`ref`, `type`): [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

Defined in: [packages/pdf/src/core/pdf-context.ts:144](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L144)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

##### Returns

[`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

Defined in: [packages/pdf/src/core/pdf-context.ts:145](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L145)

##### Parameters

###### ref

`LookupKey`

###### type1

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

***

### lookupMaybe()

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:98](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L98)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:99](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L99)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:100](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L100)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:101](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L101)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:102](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L102)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): `PDFNull` \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:103](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L103)

##### Parameters

###### ref

`LookupKey`

###### type

`PDFNull`

##### Returns

`PDFNull` \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:104](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L104)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:105](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L105)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:106](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L106)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type`): [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:107](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L107)

##### Parameters

###### ref

`LookupKey`

###### type

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

##### Returns

[`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/pdf-context.ts:108](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L108)

##### Parameters

###### ref

`LookupKey`

###### type1

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### nextRef()

> **nextRef**(): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:83](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L83)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

***

### obj()

#### Call Signature

> **obj**(`literal`): `PDFNull`

Defined in: [packages/pdf/src/core/pdf-context.ts:184](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L184)

##### Parameters

###### literal

`null` | `undefined`

##### Returns

`PDFNull`

#### Call Signature

> **obj**(`literal`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/pdf-context.ts:185](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L185)

##### Parameters

###### literal

`string`

##### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Call Signature

> **obj**(`literal`): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

Defined in: [packages/pdf/src/core/pdf-context.ts:186](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L186)

##### Parameters

###### literal

`number`

##### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### Call Signature

> **obj**(`literal`): [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

Defined in: [packages/pdf/src/core/pdf-context.ts:187](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L187)

##### Parameters

###### literal

`boolean`

##### Returns

[`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

#### Call Signature

> **obj**(`literal`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/pdf-context.ts:188](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L188)

##### Parameters

###### literal

`LiteralObject`

##### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Call Signature

> **obj**(`literal`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/pdf-context.ts:189](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L189)

##### Parameters

###### literal

`LiteralArray`

##### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

***

### register()

> **register**(`object`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/pdf-context.ts:88](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L88)

#### Parameters

##### object

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

***

### stream()

> **stream**(`contents`, `dict`): [`PDFRawStream`](../wiki/@chr33s.pdf..Class.PDFRawStream)

Defined in: [packages/pdf/src/core/pdf-context.ts:275](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L275)

#### Parameters

##### contents

`string` | `Uint8Array`\<`ArrayBufferLike`\>

##### dict

`LiteralObject` = `{}`

#### Returns

[`PDFRawStream`](../wiki/@chr33s.pdf..Class.PDFRawStream)

***

### create()

> `static` **create**(): `PDFContext`

Defined in: [packages/pdf/src/core/pdf-context.ts:48](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/pdf-context.ts#L48)

#### Returns

`PDFContext`
