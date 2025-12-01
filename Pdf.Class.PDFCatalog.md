[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFCatalog

# Class: PDFCatalog

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L10)

## Extends

- [`PDFDict`](../wiki/Pdf.Class.PDFDict)

## Constructors

### Constructor

> `protected` **new PDFCatalog**(`map`, `context`): `PDFCatalog`

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L27)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFCatalog`

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`constructor`](../wiki/Pdf.Class.PDFDict#constructor)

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

## Methods

### AcroForm()

> **AcroForm**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L24)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

***

### asMap()

> **asMap**(): `Map`\<[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\>

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:152](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L152)

#### Returns

`Map`\<[`PDFName`](../wiki/Pdf.Class.PDFName), [`PDFObject`](../wiki/Pdf.Class.PDFObject)\>

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`asMap`](../wiki/Pdf.Class.PDFDict#asmap)

***

### AttachedFiles()

> **AttachedFiles**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:32](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L32)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### clone()

> **clone**(`context?`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-dict.ts:166](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/objects/pdf-dict.ts#L166)

#### Parameters

##### context?

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFDict`](../wiki/Pdf.Class.PDFDict).[`clone`](../wiki/Pdf.Class.PDFDict#clone)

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

### getAcroForm()

> **getAcroForm**(): [`PDFAcroForm`](../wiki/Pdf.Class.PDFAcroForm) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L36)

#### Returns

[`PDFAcroForm`](../wiki/Pdf.Class.PDFAcroForm) \| `undefined`

***

### getOrCreateAcroForm()

> **getOrCreateAcroForm**(): [`PDFAcroForm`](../wiki/Pdf.Class.PDFAcroForm)

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L42)

#### Returns

[`PDFAcroForm`](../wiki/Pdf.Class.PDFAcroForm)

***

### getOrCreateViewerPreferences()

> **getOrCreateViewerPreferences**(): [`ViewerPreferences`](../wiki/Pdf.Class.ViewerPreferences)

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:62](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L62)

#### Returns

[`ViewerPreferences`](../wiki/Pdf.Class.ViewerPreferences)

***

### getViewerPreferences()

> **getViewerPreferences**(): [`ViewerPreferences`](../wiki/Pdf.Class.ViewerPreferences) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L56)

#### Returns

[`ViewerPreferences`](../wiki/Pdf.Class.ViewerPreferences) \| `undefined`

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

### insertLeafNode()

> **insertLeafNode**(`leafRef`, `index`): [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:79](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L79)

Inserts the given ref as a leaf node of this catalog's page tree at the
specified index (zero-based). Also increments the `Count` of each node in
the page tree hierarchy to accomodate the new page.

Returns the ref of the PDFPageTree node into which `leafRef` was inserted.

#### Parameters

##### leafRef

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### index

`number`

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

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

### Names()

> **Names**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L28)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

***

### Pages()

> **Pages**(): [`PDFPageTree`](../wiki/Pdf.Class.PDFPageTree)

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L20)

#### Returns

[`PDFPageTree`](../wiki/Pdf.Class.PDFPageTree)

***

### removeLeafNode()

> **removeLeafNode**(`index`): `void`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:85](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L85)

#### Parameters

##### index

`number`

#### Returns

`void`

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

### ViewerPreferences()

> **ViewerPreferences**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L52)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

***

### fromMapWithContext()

> `static` **fromMapWithContext**(`map`, `context`): `PDFCatalog`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:18](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L18)

#### Parameters

##### map

`DictMap`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFCatalog`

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

### withContextAndPages()

> `static` **withContextAndPages**(`context`, `pages`): `PDFCatalog`

Defined in: [packages/pdf/src/core/structures/pdf-catalog.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/structures/pdf-catalog.ts#L11)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### pages

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | [`PDFPageTree`](../wiki/Pdf.Class.PDFPageTree)

#### Returns

`PDFCatalog`
