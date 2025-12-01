[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFPageLeaf

# Class: PDFPageLeaf

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L11)

## Extends

- [`PDFDict`](../wiki/Pdf.Class.PDFDict)

## Properties

### context

> `readonly` **context**: [`PDFContext`](../wiki/Pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L21)

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`context`](../wiki/Pdf.Class.PDFDict#context)

***

### suppressEncryption

> **suppressEncryption**: `boolean` = `false`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L25)

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`suppressEncryption`](../wiki/Pdf.Class.PDFDict#suppressencryption)

***

### InheritableEntries

> `readonly` `static` **InheritableEntries**: `string`[]

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L12)

## Methods

### addAnnot()

> **addAnnot**(`annotRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:120](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L120)

#### Parameters

##### annotRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### addContentStream()

> **addContentStream**(`contentStreamRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:104](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L104)

#### Parameters

##### contentStreamRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### Annots()

> **Annots**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L56)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### ArtBox()

> **ArtBox**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:68](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L68)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:181](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L181)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

***

### asMap()

> **asMap**(): `Map`\<[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\>

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:152](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L152)

#### Returns

`Map`\<[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\>

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`asMap`](../wiki/Pdf.Class.PDFDict#asmap)

***

### BleedBox()

> **BleedBox**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:60](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L60)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### clone()

> **clone**(`context?`): `PDFPageLeaf`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L34)

#### Parameters

##### context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFPageLeaf`

#### Overrides

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`clone`](../wiki/Pdf.Class.PDFDict#clone)

***

### Contents()

> **Contents**(): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L52)

#### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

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

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`copyBytesInto`](../wiki/Pdf.Class.PDFDict#copybytesinto)

***

### CropBox()

> **CropBox**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:82](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L82)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### delete()

> **delete**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:148](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L148)

#### Parameters

##### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

`boolean`

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`delete`](../wiki/Pdf.Class.PDFDict#delete)

***

### entries()

> **entries**(): \[[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:41](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L41)

#### Returns

\[[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\][]

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`entries`](../wiki/Pdf.Class.PDFDict#entries)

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

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`get`](../wiki/Pdf.Class.PDFDict#get)

***

### getInheritableAttribute()

> **getInheritableAttribute**(`name`): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:92](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L92)

#### Parameters

##### name

[`PDFName`](../wiki/Pdf.Class.PDFName)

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

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`has`](../wiki/Pdf.Class.PDFDict#has)

***

### keys()

> **keys**(): [`PDFName`](../wiki/Pdf.Class.PDFName)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L33)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)[]

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`keys`](../wiki/Pdf.Class.PDFDict#keys)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:111](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L111)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

#### Call Signature

> **lookup**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:124](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L124)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

###### type2

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookup`](../wiki/Pdf.Class.PDFDict#lookup)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

#### Call Signature

> **lookupMaybe**(`key`, `type`): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:67](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L67)

##### Parameters

###### key

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

#### Call Signature

> **lookupMaybe**(`ref`, `type1`, `type2`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L80)

##### Parameters

###### ref

[`PDFName`](../wiki/Pdf.Class.PDFName)

###### type1

*typeof* [`PDFDict`](../wiki/Pdf.Class.PDFDict)

###### type2

*typeof* [`PDFStream`](../wiki/Pdf.Class.PDFStream)

##### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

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

##### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`lookupMaybe`](../wiki/Pdf.Class.PDFDict#lookupmaybe)

***

### MediaBox()

> **MediaBox**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:77](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L77)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

***

### newExtGState()

> **newExtGState**(`tag`, `extGStateRef`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:175](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L175)

#### Parameters

##### tag

`string`

##### extGStateRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### newExtGStateKey()

> **newExtGStateKey**(`tag`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:170](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L170)

#### Parameters

##### tag

`string`

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### newFontDictionary()

> **newFontDictionary**(`tag`, `fontDictRef`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:143](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L143)

#### Parameters

##### tag

`string`

##### fontDictRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### newFontDictionaryKey()

> **newFontDictionaryKey**(`tag`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:138](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L138)

#### Parameters

##### tag

`string`

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### newXObject()

> **newXObject**(`tag`, `xObjectRef`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:159](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L159)

#### Parameters

##### tag

`string`

##### xObjectRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### newXObjectKey()

> **newXObjectKey**(`tag`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:154](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L154)

#### Parameters

##### tag

`string`

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### normalize()

> **normalize**(): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:187](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L187)

#### Returns

`void`

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:228](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L228)

#### Returns

`object`

##### Annots

> **Annots**: [`PDFArray`](../wiki/Pdf.Class.PDFArray)

##### Contents

> **Contents**: [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

##### ExtGState

> **ExtGState**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Font

> **Font**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### Resources

> **Resources**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### XObject

> **XObject**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

***

### Parent()

> **Parent**(): [`PDFPageTree`](../wiki/Pdf.Class.PDFPageTree) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:48](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L48)

#### Returns

[`PDFPageTree`](../wiki/Pdf.Class.PDFPageTree) \| `undefined`

***

### removeAnnot()

> **removeAnnot**(`annotRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:125](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L125)

#### Parameters

##### annotRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### Resources()

> **Resources**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L72)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

***

### Rotate()

> **Rotate**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:87](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L87)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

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

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`set`](../wiki/Pdf.Class.PDFDict#set)

***

### setExtGState()

> **setExtGState**(`name`, `extGStateRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:165](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L165)

#### Parameters

##### name

[`PDFName`](../wiki/Pdf.Class.PDFName)

##### extGStateRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`void`

***

### setFontDictionary()

> **setFontDictionary**(`name`, `fontDictRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:133](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L133)

#### Parameters

##### name

[`PDFName`](../wiki/Pdf.Class.PDFName)

##### fontDictRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### setParent()

> **setParent**(`parentRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:100](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L100)

#### Parameters

##### parentRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### setXObject()

> **setXObject**(`name`, `xObjectRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:149](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L149)

#### Parameters

##### name

[`PDFName`](../wiki/Pdf.Class.PDFName)

##### xObjectRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:187](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L187)

#### Returns

`number`

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`sizeInBytes`](../wiki/Pdf.Class.PDFDict#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:176](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L176)

#### Returns

`string`

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`toString`](../wiki/Pdf.Class.PDFDict#tostring)

***

### TrimBox()

> **TrimBox**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:64](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L64)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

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

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`uniqueKey`](../wiki/Pdf.Class.PDFDict#uniquekey)

***

### values()

> **values**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:37](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L37)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`values`](../wiki/Pdf.Class.PDFDict#values)

***

### wrapContentStreams()

> **wrapContentStreams**(`startStream`, `endStream`): `boolean`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:110](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L110)

#### Parameters

##### startStream

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### endStream

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`boolean`

***

### fromMapWithContext()

> `static` **fromMapWithContext**(`map`, `context`, `autoNormalizeCTM`): `PDFPageLeaf`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:23](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L23)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### autoNormalizeCTM

`boolean` = `true`

#### Returns

`PDFPageLeaf`

#### Overrides

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`fromMapWithContext`](../wiki/Pdf.Class.PDFDict#frommapwithcontext)

***

### withContext()

> `static` **withContext**(`context`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L17)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`withContext`](../wiki/Pdf.Class.PDFDict#withcontext)

***

### withContextAndParent()

> `static` **withContextAndParent**(`context`, `parent`): `PDFPageLeaf`

Defined in: [packages/pdf/src/core/structures/pdf-page-leaf.ts:14](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-page-leaf.ts#L14)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### parent

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFPageLeaf`
