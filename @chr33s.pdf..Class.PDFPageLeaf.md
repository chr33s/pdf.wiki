[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFPageLeaf

# Class: PDFPageLeaf

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:11](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L11)

## Extends

- [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

## Properties

### context

> `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L21)

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`context`](../wiki/@chr33s.pdf..Class.PDFDict#context)

***

### suppressEncryption

> **suppressEncryption**: `boolean` = `false`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:25](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L25)

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`suppressEncryption`](../wiki/@chr33s.pdf..Class.PDFDict#suppressencryption)

***

### InheritableEntries

> `readonly` `static` **InheritableEntries**: `string`[]

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:12](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L12)

## Methods

### addAnnot()

> **addAnnot**(`annotRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:120](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L120)

#### Parameters

##### annotRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### addContentStream()

> **addContentStream**(`contentStreamRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:104](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L104)

#### Parameters

##### contentStreamRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### Annots()

> **Annots**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:56](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L56)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### ArtBox()

> **ArtBox**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:68](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L68)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:181](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L181)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

***

### asMap()

> **asMap**(): `Map`\<[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\>

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:152](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L152)

#### Returns

`Map`\<[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\>

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`asMap`](../wiki/@chr33s.pdf..Class.PDFDict#asmap)

***

### BleedBox()

> **BleedBox**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:60](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L60)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### clone()

> **clone**(`context?`): `PDFPageLeaf`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:34](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L34)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFPageLeaf`

#### Overrides

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`clone`](../wiki/@chr33s.pdf..Class.PDFDict#clone)

***

### Contents()

> **Contents**(): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:52](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L52)

#### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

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

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`copyBytesInto`](../wiki/@chr33s.pdf..Class.PDFDict#copybytesinto)

***

### CropBox()

> **CropBox**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:82](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L82)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### delete()

> **delete**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:148](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L148)

#### Parameters

##### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

`boolean`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`delete`](../wiki/@chr33s.pdf..Class.PDFDict#delete)

***

### entries()

> **entries**(): \[[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:41](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L41)

#### Returns

\[[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`entries`](../wiki/@chr33s.pdf..Class.PDFDict#entries)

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

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`get`](../wiki/@chr33s.pdf..Class.PDFDict#get)

***

### getInheritableAttribute()

> **getInheritableAttribute**(`name`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:92](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L92)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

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

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`has`](../wiki/@chr33s.pdf..Class.PDFDict#has)

***

### keys()

> **keys**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L33)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`keys`](../wiki/@chr33s.pdf..Class.PDFDict#keys)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:111](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L111)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:124](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L124)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

###### type2

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:67](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L67)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type

*typeof* [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:80](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L80)

##### Parameters

###### ref

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

###### type1

*typeof* [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

###### type2

*typeof* [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookupMaybe`](../wiki/@chr33s.pdf..Class.PDFDict#lookupmaybe)

***

### MediaBox()

> **MediaBox**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:77](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L77)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

***

### newExtGState()

> **newExtGState**(`tag`, `extGStateRef`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:175](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L175)

#### Parameters

##### tag

`string`

##### extGStateRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### newExtGStateKey()

> **newExtGStateKey**(`tag`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:170](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L170)

#### Parameters

##### tag

`string`

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### newFontDictionary()

> **newFontDictionary**(`tag`, `fontDictRef`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:143](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L143)

#### Parameters

##### tag

`string`

##### fontDictRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### newFontDictionaryKey()

> **newFontDictionaryKey**(`tag`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:138](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L138)

#### Parameters

##### tag

`string`

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### newXObject()

> **newXObject**(`tag`, `xObjectRef`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:159](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L159)

#### Parameters

##### tag

`string`

##### xObjectRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### newXObjectKey()

> **newXObjectKey**(`tag`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:154](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L154)

#### Parameters

##### tag

`string`

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### normalize()

> **normalize**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:187](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L187)

#### Returns

`void`

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:228](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L228)

#### Returns

`object`

##### Annots

> **Annots**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

##### Contents

> **Contents**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

##### ExtGState

> **ExtGState**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Font

> **Font**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### Resources

> **Resources**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### XObject

> **XObject**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

***

### Parent()

> **Parent**(): [`PDFPageTree`](../wiki/@chr33s.pdf..Class.PDFPageTree) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:48](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L48)

#### Returns

[`PDFPageTree`](../wiki/@chr33s.pdf..Class.PDFPageTree) \| `undefined`

***

### removeAnnot()

> **removeAnnot**(`annotRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:125](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L125)

#### Parameters

##### annotRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### Resources()

> **Resources**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:72](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L72)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

***

### Rotate()

> **Rotate**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:87](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L87)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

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

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`set`](../wiki/@chr33s.pdf..Class.PDFDict#set)

***

### setExtGState()

> **setExtGState**(`name`, `extGStateRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:165](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L165)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### extGStateRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`void`

***

### setFontDictionary()

> **setFontDictionary**(`name`, `fontDictRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:133](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L133)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### fontDictRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### setParent()

> **setParent**(`parentRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:100](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L100)

#### Parameters

##### parentRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### setXObject()

> **setXObject**(`name`, `xObjectRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:149](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L149)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### xObjectRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:187](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L187)

#### Returns

`number`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFDict#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:176](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L176)

#### Returns

`string`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`toString`](../wiki/@chr33s.pdf..Class.PDFDict#tostring)

***

### TrimBox()

> **TrimBox**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:64](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L64)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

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

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`uniqueKey`](../wiki/@chr33s.pdf..Class.PDFDict#uniquekey)

***

### values()

> **values**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:37](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L37)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`values`](../wiki/@chr33s.pdf..Class.PDFDict#values)

***

### wrapContentStreams()

> **wrapContentStreams**(`startStream`, `endStream`): `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:110](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L110)

#### Parameters

##### startStream

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### endStream

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`boolean`

***

### fromMapWithContext()

> `static` **fromMapWithContext**(`map`, `context`, `autoNormalizeCTM`): `PDFPageLeaf`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:23](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L23)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### autoNormalizeCTM

`boolean` = `true`

#### Returns

`PDFPageLeaf`

#### Overrides

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`fromMapWithContext`](../wiki/@chr33s.pdf..Class.PDFDict#frommapwithcontext)

***

### withContext()

> `static` **withContext**(`context`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:17](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/objects/pdf-dict.ts#L17)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`withContext`](../wiki/@chr33s.pdf..Class.PDFDict#withcontext)

***

### withContextAndParent()

> `static` **withContextAndParent**(`context`, `parent`): `PDFPageLeaf`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:14](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/structures/pdf-page-leaf.ts#L14)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### parent

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFPageLeaf`
