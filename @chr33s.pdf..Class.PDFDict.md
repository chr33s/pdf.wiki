[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFDict

# Class: PDFDict

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L16)

## Extends

- [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Extended by

- [`PDFCatalog`](../wiki/@chr33s.pdf..Class.PDFCatalog)
- [`PDFPageLeaf`](../wiki/@chr33s.pdf..Class.PDFPageLeaf)
- [`PDFPageTree`](../wiki/@chr33s.pdf..Class.PDFPageTree)

## Constructors

### Constructor

> `protected` **new PDFDict**(`map`, `context`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:27](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L27)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFDict`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`constructor`](../wiki/@chr33s.pdf..Class.PDFObject#constructor)

## Properties

### context

> `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L21)

***

### suppressEncryption

> **suppressEncryption**: `boolean` = `false`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:25](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L25)

## Methods

### asMap()

> **asMap**(): `Map`\<[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\>

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:152](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L152)

#### Returns

`Map`\<[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\>

***

### clone()

> **clone**(`context?`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:166](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L166)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFDict`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`clone`](../wiki/@chr33s.pdf..Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:197](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L197)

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

### delete()

> **delete**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:148](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L148)

#### Parameters

##### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

`boolean`

***

### entries()

> **entries**(): \[[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:41](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L41)

#### Returns

\[[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

***

### get()

> **get**(`key`, `preservePDFNull`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:49](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L49)

#### Parameters

##### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### preservePDFNull

`boolean` = `false`

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

***

### has()

> **has**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:60](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L60)

#### Parameters

##### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

`boolean`

***

### keys()

> **keys**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L33)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

***

### lookup()

#### Call Signature

> **lookup**(`key`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:108](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L108)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Call Signature

> **lookup**(`key`, `type`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:109](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L109)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:110](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L110)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

#### Call Signature

> **lookup**(`key`, `type`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:111](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L111)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* `PDFDict`

##### Returns

`PDFDict`

#### Call Signature

> **lookup**(`key`, `type`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:112](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L112)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:113](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L113)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Call Signature

> **lookup**(`key`, `type`): `PDFNull`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:114](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L114)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

`PDFNull`

##### Returns

`PDFNull`

#### Call Signature

> **lookup**(`key`, `type`): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:115](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L115)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:116](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L116)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:117](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L117)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:118](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L118)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

##### Returns

[`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:119](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L119)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:124](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L124)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* `PDFDict`

###### type2

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `PDFDict`

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`, `type3`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:125](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L125)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

###### type3

*typeof* [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

***

### lookupMaybe()

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:65](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L65)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:66](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L66)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool)

##### Returns

[`PDFBool`](../wiki/@chr33s.pdf..Class.PDFBool) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): `PDFDict` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:67](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L67)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* `PDFDict`

##### Returns

`PDFDict` \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:68](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L68)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:69](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L69)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): `PDFNull` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:70](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L70)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

`PDFNull`

##### Returns

`PDFNull` \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:71](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L71)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

##### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:72](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L72)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:73](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L73)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:74](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L74)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

##### Returns

[`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:75](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L75)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `PDFDict` \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:80](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L80)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* `PDFDict`

###### type2

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| `PDFDict` \| `undefined`

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`, `type3`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:85](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L85)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

###### type2

*typeof* [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

###### type3

*typeof* [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### set()

> **set**(`key`, `value`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:45](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L45)

#### Parameters

##### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### value

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Returns

`void`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:187](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L187)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:176](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L176)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`toString`](../wiki/@chr33s.pdf..Class.PDFObject#tostring)

***

### uniqueKey()

> **uniqueKey**(`tag`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:157](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L157)

Generate a random key that doesn't exist in current key set

#### Parameters

##### tag

`string` = `""`

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### values()

> **values**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L37)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

***

### fromMapWithContext()

> `static` **fromMapWithContext**(`map`, `context`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:19](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L19)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFDict`

***

### withContext()

> `static` **withContext**(`context`): `PDFDict`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:17](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L17)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFDict`
