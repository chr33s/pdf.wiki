[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFParser

# Class: PDFParser

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-parser.ts#L28)

## Extends

- [`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser)

## Constructors

### Constructor

> **new PDFParser**(`pdfBytes`, `objectsPerTick`, `throwOnInvalidObject`, `warnOnInvalidObjects`, `capNumbers`, `cryptoFactory?`): `PDFParser`

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-parser.ts#L52)

#### Parameters

##### pdfBytes

`Uint8Array`

##### objectsPerTick

`number` = `Infinity`

##### throwOnInvalidObject

`boolean` = `false`

##### warnOnInvalidObjects

`boolean` = `false`

##### capNumbers

`boolean` = `false`

##### cryptoFactory?

`CipherTransformFactory`

#### Returns

`PDFParser`

#### Overrides

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`constructor`](../wiki/Pdf.Class.PDFObjectParser#constructor)

## Properties

### bytes

> `protected` `readonly` **bytes**: `ByteStream`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L12)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`bytes`](../wiki/Pdf.Class.PDFObjectParser#bytes)

***

### capNumbers

> `protected` `readonly` **capNumbers**: `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L13)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`capNumbers`](../wiki/Pdf.Class.PDFObjectParser#capnumbers)

***

### context

> `protected` `readonly` **context**: [`PDFContext`](../wiki/Pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:41](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L41)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`context`](../wiki/Pdf.Class.PDFObjectParser#context)

## Methods

### findEndOfStreamFallback()

> `protected` **findEndOfStreamFallback**(`startPos`): `number`

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:272](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L272)

#### Parameters

##### startPos

[`Position`](../wiki/Pdf.Interface.Position)

#### Returns

`number`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`findEndOfStreamFallback`](../wiki/Pdf.Class.PDFObjectParser#findendofstreamfallback)

***

### matchKeyword()

> `protected` **matchKeyword**(`keyword`): `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:107](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L107)

#### Parameters

##### keyword

`number`[]

#### Returns

`boolean`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`matchKeyword`](../wiki/Pdf.Class.PDFObjectParser#matchkeyword)

***

### parseArray()

> `protected` **parseArray**(`ref?`): [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:177](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L177)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseArray`](../wiki/Pdf.Class.PDFObjectParser#parsearray)

***

### parseDict()

> `protected` **parseDict**(`ref?`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:191](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L191)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseDict`](../wiki/Pdf.Class.PDFObjectParser#parsedict)

***

### parseDictOrStream()

> `protected` **parseDictOrStream**(`ref?`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:226](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L226)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseDictOrStream`](../wiki/Pdf.Class.PDFObjectParser#parsedictorstream)

***

### parseDocument()

> **parseDocument**(): `Promise`\<[`PDFContext`](../wiki/Pdf.Class.PDFContext)\>

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:67](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-parser.ts#L67)

#### Returns

`Promise`\<[`PDFContext`](../wiki/Pdf.Class.PDFContext)\>

***

### parseHexString()

> `protected` **parseHexString**(`ref?`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:96](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L96)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseHexString`](../wiki/Pdf.Class.PDFObjectParser#parsehexstring)

***

### parseName()

> `protected` **parseName**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:163](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L163)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseName`](../wiki/Pdf.Class.PDFObjectParser#parsename)

***

### parseNumberOrRef()

> `protected` **parseNumberOrRef**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:77](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L77)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| [`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseNumberOrRef`](../wiki/Pdf.Class.PDFObjectParser#parsenumberorref)

***

### parseObject()

> **parseObject**(`ref?`): [`PDFObject`](../wiki/Pdf.Class.PDFObject)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L56)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseObject`](../wiki/Pdf.Class.PDFObjectParser#parseobject)

***

### parseRawInt()

> `protected` **parseRawInt**(): `number`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L20)

#### Returns

`number`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseRawInt`](../wiki/Pdf.Class.PDFObjectParser#parserawint)

***

### parseRawNumber()

> `protected` **parseRawNumber**(): `number`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L40)

#### Returns

`number`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseRawNumber`](../wiki/Pdf.Class.PDFObjectParser#parserawnumber)

***

### parseString()

> `protected` **parseString**(`ref?`): [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:120](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L120)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`parseString`](../wiki/Pdf.Class.PDFObjectParser#parsestring)

***

### skipComment()

> `protected` **skipComment**(): `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:92](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L92)

#### Returns

`boolean`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`skipComment`](../wiki/Pdf.Class.PDFObjectParser#skipcomment)

***

### skipLine()

> `protected` **skipLine**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:84](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L84)

#### Returns

`void`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`skipLine`](../wiki/Pdf.Class.PDFObjectParser#skipline)

***

### skipWhitespace()

> `protected` **skipWhitespace**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:78](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L78)

#### Returns

`void`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`skipWhitespace`](../wiki/Pdf.Class.PDFObjectParser#skipwhitespace)

***

### skipWhitespaceAndComments()

> `protected` **skipWhitespaceAndComments**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:102](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L102)

#### Returns

`void`

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`skipWhitespaceAndComments`](../wiki/Pdf.Class.PDFObjectParser#skipwhitespaceandcomments)

***

### forBytes()

> `static` **forBytes**(`bytes`, `context`, `capNumbers?`): [`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:35](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L35)

#### Parameters

##### bytes

`Uint8Array`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### capNumbers?

`boolean`

#### Returns

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`forBytes`](../wiki/Pdf.Class.PDFObjectParser#forbytes)

***

### forByteStream()

> `static` **forByteStream**(`byteStream`, `context`, `capNumbers`): [`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L38)

#### Parameters

##### byteStream

`ByteStream`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### capNumbers

`boolean` = `false`

#### Returns

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser)

#### Inherited from

[`PDFObjectParser`](../wiki/Pdf.Class.PDFObjectParser).[`forByteStream`](../wiki/Pdf.Class.PDFObjectParser#forbytestream)

***

### forBytesWithOptions()

> `static` **forBytesWithOptions**(`pdfBytes`, `objectsPerTick?`, `throwOnInvalidObject?`, `warnOnInvalidObjects?`, `capNumbers?`, `cryptoFactory?`): `PDFParser`

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-parser.ts#L29)

#### Parameters

##### pdfBytes

`Uint8Array`

##### objectsPerTick?

`number`

##### throwOnInvalidObject?

`boolean`

##### warnOnInvalidObjects?

`boolean`

##### capNumbers?

`boolean`

##### cryptoFactory?

`CipherTransformFactory`

#### Returns

`PDFParser`
