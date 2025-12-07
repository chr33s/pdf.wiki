[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / DecodeStream

# Class: DecodeStream

Defined in: [decode-stream.ts:8](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L8)

## Indexable

\[`key`: `string`\]: `any`

## Constructors

### Constructor

> **new DecodeStream**(`buffer`): `DecodeStream`

Defined in: [decode-stream.ts:28](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L28)

#### Parameters

##### buffer

`Uint8Array`\<`ArrayBufferLike`\> | `Buffer`\<`ArrayBufferLike`\>

#### Returns

`DecodeStream`

## Properties

### buffer

> **buffer**: `Uint8Array`

Defined in: [decode-stream.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L24)

***

### length

> **length**: `number`

Defined in: [decode-stream.ts:23](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L23)

***

### pos

> **pos**: `number` = `0`

Defined in: [decode-stream.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L22)

***

### view

> **view**: `DataView`

Defined in: [decode-stream.ts:25](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L25)

***

### TYPES

> `readonly` `static` **TYPES**: `object`

Defined in: [decode-stream.ts:9](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L9)

#### Double

> `readonly` **Double**: `8` = `8`

#### Float

> `readonly` **Float**: `4` = `4`

#### Int16

> `readonly` **Int16**: `2` = `2`

#### Int24

> `readonly` **Int24**: `3` = `3`

#### Int32

> `readonly` **Int32**: `4` = `4`

#### Int8

> `readonly` **Int8**: `1` = `1`

#### UInt16

> `readonly` **UInt16**: `2` = `2`

#### UInt24

> `readonly` **UInt24**: `3` = `3`

#### UInt32

> `readonly` **UInt32**: `4` = `4`

#### UInt8

> `readonly` **UInt8**: `1` = `1`

## Methods

### readBuffer()

> **readBuffer**(`length`): `Uint8Array`

Defined in: [decode-stream.ts:46](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L46)

#### Parameters

##### length

`number`

#### Returns

`Uint8Array`

***

### readInt24BE()

> **readInt24BE**(): `number`

Defined in: [decode-stream.ts:58](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L58)

#### Returns

`number`

***

### readInt24LE()

> **readInt24LE**(): `number`

Defined in: [decode-stream.ts:62](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L62)

#### Returns

`number`

***

### readString()

> **readString**(`length`, `encoding`): `string` \| `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [decode-stream.ts:34](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L34)

#### Parameters

##### length

`number`

##### encoding

`string` = `"ascii"`

#### Returns

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

***

### readUInt24BE()

> **readUInt24BE**(): `number`

Defined in: [decode-stream.ts:50](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L50)

#### Returns

`number`

***

### readUInt24LE()

> **readUInt24LE**(): `number`

Defined in: [decode-stream.ts:54](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/decode-stream.ts#L54)

#### Returns

`number`
