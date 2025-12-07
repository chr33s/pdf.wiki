[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFStream

# Class: PDFStream

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:9](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L9)

## Extends

- [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

## Extended by

- [`PDFRawStream`](../wiki/@chr33s.pdf..Class.PDFRawStream)
- [`PDFFlateStream`](../wiki/@chr33s.pdf..Class.PDFFlateStream)

## Constructors

### Constructor

> **new PDFStream**(`dict`): `PDFStream`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:12](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L12)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`PDFStream`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`constructor`](../wiki/@chr33s.pdf..Class.PDFObject#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L10)

## Methods

### clone()

> **clone**(`_context?`): `PDFStream`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:17](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L17)

#### Parameters

##### \_context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFStream`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`clone`](../wiki/@chr33s.pdf..Class.PDFObject#clone)

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:56](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L56)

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

### getContents()

> **getContents**(): `Uint8Array`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:25](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L25)

#### Returns

`Uint8Array`

***

### getContentsSize()

> **getContentsSize**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L29)

#### Returns

`number`

***

### getContentsString()

> **getContentsString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:21](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L21)

#### Returns

`string`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:42](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L42)

#### Returns

`number`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`sizeInBytes`](../wiki/@chr33s.pdf..Class.PDFObject#sizeinbytes)

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:47](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L47)

#### Returns

`string`

#### Overrides

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject).[`toString`](../wiki/@chr33s.pdf..Class.PDFObject#tostring)

***

### updateContents()

> **updateContents**(`_contents`): `void`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:33](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L33)

#### Parameters

##### \_contents

`Uint8Array`

#### Returns

`void`

***

### updateDict()

> **updateDict**(): `void`

Defined in: [packages/pdf/src/core/objects/pdf-stream.ts:37](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/objects/pdf-stream.ts#L37)

#### Returns

`void`
