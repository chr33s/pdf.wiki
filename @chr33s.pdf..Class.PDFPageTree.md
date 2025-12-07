[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFPageTree

# Class: PDFPageTree

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:12](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L12)

## Extends

- [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

## Constructors

### Constructor

> `protected` **new PDFPageTree**(`map`, `context`): `PDFPageTree`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:27](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L27)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFPageTree`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`constructor`](../wiki/@chr33s.pdf..Class.PDFDict#constructor)

## Properties

### context

> `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:21](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L21)

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`context`](../wiki/@chr33s.pdf..Class.PDFDict#context)

***

### suppressEncryption

> **suppressEncryption**: `boolean` = `false`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:25](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L25)

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`suppressEncryption`](../wiki/@chr33s.pdf..Class.PDFDict#suppressencryption)

## Methods

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:149](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L149)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

***

### asMap()

> **asMap**(): `Map`\<[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\>

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:152](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L152)

#### Returns

`Map`\<[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\>

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`asMap`](../wiki/@chr33s.pdf..Class.PDFDict#asmap)

***

### clone()

> **clone**(`context?`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:166](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L166)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`clone`](../wiki/@chr33s.pdf..Class.PDFDict#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:197](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L197)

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

### Count()

> **Count**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:32](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L32)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

***

### delete()

> **delete**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:148](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L148)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:41](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L41)

#### Returns

\[[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName), [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)\][]

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`entries`](../wiki/@chr33s.pdf..Class.PDFDict#entries)

***

### get()

> **get**(`key`, `preservePDFNull`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:49](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L49)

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

### has()

> **has**(`key`): `boolean`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:60](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L60)

#### Parameters

##### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

`boolean`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`has`](../wiki/@chr33s.pdf..Class.PDFDict#has)

***

### insertLeafNode()

> **insertLeafNode**(`leafRef`, `targetIndex`): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:55](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L55)

Inserts the given ref as a leaf node of this page tree at the specified
index (zero-based). Also increments the `Count` of each page tree in the
hierarchy to accomodate the new page.

Returns the ref of the PDFPageTree node into which `leafRef` was inserted,
or `undefined` if it was inserted into the root node (the PDFPageTree upon
which the method was first called).

#### Parameters

##### leafRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### targetIndex

`number`

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

***

### keys()

> **keys**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:33](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L33)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`keys`](../wiki/@chr33s.pdf..Class.PDFDict#keys)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:28](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L28)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

***

### lookup()

#### Call Signature

> **lookup**(`key`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:108](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L108)

##### Parameters

###### key

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

##### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

##### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`lookup`](../wiki/@chr33s.pdf..Class.PDFDict#lookup)

#### Call Signature

> **lookup**(`key`, `type`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:109](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L109)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:110](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L110)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:111](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L111)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:112](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L112)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:113](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L113)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:114](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L114)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:115](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L115)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:116](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L116)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:117](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L117)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:118](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L118)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:119](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L119)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:124](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L124)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:125](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L125)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:65](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L65)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:66](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L66)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:67](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L67)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:68](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L68)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:69](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L69)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:70](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L70)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:71](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L71)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:72](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L72)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:73](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L73)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:74](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L74)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:75](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L75)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:80](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L80)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:85](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L85)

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

### Parent()

> **Parent**(): `PDFPageTree` \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:24](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L24)

#### Returns

`PDFPageTree` \| `undefined`

***

### pushLeafNode()

> **pushLeafNode**(`leafRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:41](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L41)

#### Parameters

##### leafRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### pushTreeNode()

> **pushTreeNode**(`treeRef`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:36](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L36)

#### Parameters

##### treeRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### removeLeafNode()

> **removeLeafNode**(`targetIndex`, `prune`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:108](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L108)

Removes the leaf node at the specified index (zero-based) from this page
tree. Also decrements the `Count` of each page tree in the hierarchy to
account for the removed page.

If `prune` is true, then intermediate tree nodes will be removed from the
tree if they contain 0 children after the leaf node is removed.

#### Parameters

##### targetIndex

`number`

##### prune

`boolean` = `true`

#### Returns

`void`

***

### set()

> **set**(`key`, `value`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:45](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L45)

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

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:187](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L187)

#### Returns

`number`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFDict#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:176](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L176)

#### Returns

`string`

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`toString`](../wiki/@chr33s.pdf..Class.PDFDict#tostring)

***

### traverse()

> **traverse**(`visitor`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:156](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L156)

Performs a Post-Order traversal of this page tree

#### Parameters

##### visitor

(`node`, `ref`) => `any`

#### Returns

`void`

***

### uniqueKey()

> **uniqueKey**(`tag`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:157](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L157)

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

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:37](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/objects/pdf-dict.ts#L37)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

#### Inherited from

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`values`](../wiki/@chr33s.pdf..Class.PDFDict#values)

***

### fromMapWithContext()

> `static` **fromMapWithContext**(`map`, `context`): `PDFPageTree`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:22](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L22)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFPageTree`

#### Overrides

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`fromMapWithContext`](../wiki/@chr33s.pdf..Class.PDFDict#frommapwithcontext)

***

### withContext()

> `static` **withContext**(`context`, `parent?`): `PDFPageTree`

Defined in: [packages/pdf/src/core/structures/pdf-page-tree.ts:13](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/structures/pdf-page-tree.ts#L13)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### parent?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFPageTree`

#### Overrides

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict).[`withContext`](../wiki/@chr33s.pdf..Class.PDFDict#withcontext)
