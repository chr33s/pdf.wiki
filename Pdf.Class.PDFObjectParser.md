[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFObjectParser

# Class: PDFObjectParser

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L34)

## Extends

- `BaseParser`

## Extended by

- [`PDFObjectStreamParser`](../wiki/Pdf.Class.PDFObjectStreamParser)
- [`PDFParser`](../wiki/Pdf.Class.PDFParser)

## Constructors

### Constructor

> **new PDFObjectParser**(`byteStream`, `context`, `capNumbers`, `cryptoFactory?`): `PDFObjectParser`

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:44](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L44)

#### Parameters

##### byteStream

`ByteStream`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### capNumbers

`boolean` = `false`

##### cryptoFactory?

`CipherTransformFactory`

#### Returns

`PDFObjectParser`

#### Overrides

`BaseParser.constructor`

## Properties

### bytes

> `protected` `readonly` **bytes**: `ByteStream`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L12)

#### Inherited from

`BaseParser.bytes`

***

### capNumbers

> `protected` `readonly` **capNumbers**: `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L13)

#### Inherited from

`BaseParser.capNumbers`

***

### context

> `protected` `readonly` **context**: [`PDFContext`](../wiki/Pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:41](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L41)

## Methods

### findEndOfStreamFallback()

> `protected` **findEndOfStreamFallback**(`startPos`): `number`

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:272](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L272)

#### Parameters

##### startPos

[`Position`](../wiki/Pdf.Interface.Position)

#### Returns

`number`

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

`BaseParser.matchKeyword`

***

### parseArray()

> `protected` **parseArray**(`ref?`): [`PDFArray`](../wiki/Pdf.Class.PDFArray)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:177](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L177)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray)

***

### parseDict()

> `protected` **parseDict**(`ref?`): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:191](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L191)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

***

### parseDictOrStream()

> `protected` **parseDictOrStream**(`ref?`): [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:226](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L226)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

***

### parseHexString()

> `protected` **parseHexString**(`ref?`): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:96](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L96)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString)

***

### parseName()

> `protected` **parseName**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:163](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L163)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### parseNumberOrRef()

> `protected` **parseNumberOrRef**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:77](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L77)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| [`PDFRef`](../wiki/Pdf.Class.PDFRef)

***

### parseObject()

> **parseObject**(`ref?`): [`PDFObject`](../wiki/Pdf.Class.PDFObject)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L56)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject)

***

### parseRawInt()

> `protected` **parseRawInt**(): `number`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L20)

#### Returns

`number`

#### Inherited from

`BaseParser.parseRawInt`

***

### parseRawNumber()

> `protected` **parseRawNumber**(): `number`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L40)

#### Returns

`number`

#### Inherited from

`BaseParser.parseRawNumber`

***

### parseString()

> `protected` **parseString**(`ref?`): [`PDFString`](../wiki/Pdf.Class.PDFString)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:120](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L120)

#### Parameters

##### ref?

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFString`](../wiki/Pdf.Class.PDFString)

***

### skipComment()

> `protected` **skipComment**(): `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:92](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L92)

#### Returns

`boolean`

#### Inherited from

`BaseParser.skipComment`

***

### skipLine()

> `protected` **skipLine**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:84](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L84)

#### Returns

`void`

#### Inherited from

`BaseParser.skipLine`

***

### skipWhitespace()

> `protected` **skipWhitespace**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:78](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L78)

#### Returns

`void`

#### Inherited from

`BaseParser.skipWhitespace`

***

### skipWhitespaceAndComments()

> `protected` **skipWhitespaceAndComments**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:102](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/base-parser.ts#L102)

#### Returns

`void`

#### Inherited from

`BaseParser.skipWhitespaceAndComments`

***

### forBytes()

> `static` **forBytes**(`bytes`, `context`, `capNumbers?`): `PDFObjectParser`

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:35](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L35)

#### Parameters

##### bytes

`Uint8Array`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### capNumbers?

`boolean`

#### Returns

`PDFObjectParser`

***

### forByteStream()

> `static` **forByteStream**(`byteStream`, `context`, `capNumbers`): `PDFObjectParser`

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/parser/pdf-object-parser.ts#L38)

#### Parameters

##### byteStream

`ByteStream`

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### capNumbers

`boolean` = `false`

#### Returns

`PDFObjectParser`
