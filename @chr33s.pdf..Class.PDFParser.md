[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFParser

# Class: PDFParser

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:28](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-parser.ts#L28)

## Extends

- [`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser)

## Constructors

### Constructor

> **new PDFParser**(`pdfBytes`, `objectsPerTick`, `throwOnInvalidObject`, `warnOnInvalidObjects`, `capNumbers`, `cryptoFactory?`): `PDFParser`

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:52](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-parser.ts#L52)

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

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`constructor`](../wiki/@chr33s.pdf..Class.PDFObjectParser#constructor)

## Properties

### bytes

> `protected` `readonly` **bytes**: `ByteStream`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:12](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L12)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`bytes`](../wiki/@chr33s.pdf..Class.PDFObjectParser#bytes)

***

### capNumbers

> `protected` `readonly` **capNumbers**: `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:13](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L13)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`capNumbers`](../wiki/@chr33s.pdf..Class.PDFObjectParser#capnumbers)

***

### context

> `protected` `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:41](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L41)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`context`](../wiki/@chr33s.pdf..Class.PDFObjectParser#context)

## Methods

### findEndOfStreamFallback()

> `protected` **findEndOfStreamFallback**(`startPos`): `number`

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:272](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L272)

#### Parameters

##### startPos

[`Position`](../wiki/@chr33s.pdf..Interface.Position)

#### Returns

`number`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`findEndOfStreamFallback`](../wiki/@chr33s.pdf..Class.PDFObjectParser#findendofstreamfallback)

***

### matchKeyword()

> `protected` **matchKeyword**(`keyword`): `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:107](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L107)

#### Parameters

##### keyword

`number`[]

#### Returns

`boolean`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`matchKeyword`](../wiki/@chr33s.pdf..Class.PDFObjectParser#matchkeyword)

***

### parseArray()

> `protected` **parseArray**(`ref?`): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:177](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L177)

#### Parameters

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseArray`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsearray)

***

### parseDict()

> `protected` **parseDict**(`ref?`): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:191](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L191)

#### Parameters

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseDict`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsedict)

***

### parseDictOrStream()

> `protected` **parseDictOrStream**(`ref?`): [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:226](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L226)

#### Parameters

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseDictOrStream`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsedictorstream)

***

### parseDocument()

> **parseDocument**(): `Promise`\<[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)\>

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:67](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-parser.ts#L67)

#### Returns

`Promise`\<[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)\>

***

### parseHexString()

> `protected` **parseHexString**(`ref?`): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:96](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L96)

#### Parameters

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseHexString`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsehexstring)

***

### parseName()

> `protected` **parseName**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:163](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L163)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseName`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsename)

***

### parseNumberOrRef()

> `protected` **parseNumberOrRef**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:77](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L77)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseNumberOrRef`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsenumberorref)

***

### parseObject()

> **parseObject**(`ref?`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:56](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L56)

#### Parameters

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseObject`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parseobject)

***

### parseRawInt()

> `protected` **parseRawInt**(): `number`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:20](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L20)

#### Returns

`number`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseRawInt`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parserawint)

***

### parseRawNumber()

> `protected` **parseRawNumber**(): `number`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:40](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L40)

#### Returns

`number`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseRawNumber`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parserawnumber)

***

### parseString()

> `protected` **parseString**(`ref?`): [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:120](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L120)

#### Parameters

##### ref?

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`parseString`](../wiki/@chr33s.pdf..Class.PDFObjectParser#parsestring)

***

### skipComment()

> `protected` **skipComment**(): `boolean`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:92](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L92)

#### Returns

`boolean`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`skipComment`](../wiki/@chr33s.pdf..Class.PDFObjectParser#skipcomment)

***

### skipLine()

> `protected` **skipLine**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:84](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L84)

#### Returns

`void`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`skipLine`](../wiki/@chr33s.pdf..Class.PDFObjectParser#skipline)

***

### skipWhitespace()

> `protected` **skipWhitespace**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:78](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L78)

#### Returns

`void`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`skipWhitespace`](../wiki/@chr33s.pdf..Class.PDFObjectParser#skipwhitespace)

***

### skipWhitespaceAndComments()

> `protected` **skipWhitespaceAndComments**(): `void`

Defined in: [packages/pdf/src/core/parser/base-parser.ts:102](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/base-parser.ts#L102)

#### Returns

`void`

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`skipWhitespaceAndComments`](../wiki/@chr33s.pdf..Class.PDFObjectParser#skipwhitespaceandcomments)

***

### forBytes()

> `static` **forBytes**(`bytes`, `context`, `capNumbers?`): [`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:35](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L35)

#### Parameters

##### bytes

`Uint8Array`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### capNumbers?

`boolean`

#### Returns

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`forBytes`](../wiki/@chr33s.pdf..Class.PDFObjectParser#forbytes)

***

### forByteStream()

> `static` **forByteStream**(`byteStream`, `context`, `capNumbers`): [`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser)

Defined in: [packages/pdf/src/core/parser/pdf-object-parser.ts:38](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-object-parser.ts#L38)

#### Parameters

##### byteStream

`ByteStream`

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### capNumbers

`boolean` = `false`

#### Returns

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser)

#### Inherited from

[`PDFObjectParser`](../wiki/@chr33s.pdf..Class.PDFObjectParser).[`forByteStream`](../wiki/@chr33s.pdf..Class.PDFObjectParser#forbytestream)

***

### forBytesWithOptions()

> `static` **forBytesWithOptions**(`pdfBytes`, `objectsPerTick?`, `throwOnInvalidObject?`, `warnOnInvalidObjects?`, `capNumbers?`, `cryptoFactory?`): `PDFParser`

Defined in: [packages/pdf/src/core/parser/pdf-parser.ts:29](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/parser/pdf-parser.ts#L29)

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
