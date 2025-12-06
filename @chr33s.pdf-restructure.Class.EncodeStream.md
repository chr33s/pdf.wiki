[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / EncodeStream

# Class: EncodeStream

Defined in: [encode-stream.ts:6](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L6)

## Indexable

\[`key`: `string`\]: `any`

## Constructors

### Constructor

> **new EncodeStream**(`buffer`): `EncodeStream`

Defined in: [encode-stream.ts:12](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L12)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`EncodeStream`

## Properties

### buffer

> **buffer**: `Uint8Array`

Defined in: [encode-stream.ts:7](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L7)

***

### pos

> **pos**: `number` = `0`

Defined in: [encode-stream.ts:9](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L9)

***

### view

> **view**: `DataView`

Defined in: [encode-stream.ts:8](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L8)

## Methods

### ensureCapacity()

> **ensureCapacity**(`bytes`): `void`

Defined in: [encode-stream.ts:21](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L21)

Ensure the buffer has enough space for the given number of bytes.
If not, grow the buffer.

#### Parameters

##### bytes

`number`

#### Returns

`void`

***

### fill()

> **fill**(`val`, `length`): `void`

Defined in: [encode-stream.ts:99](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L99)

#### Parameters

##### val

`number`

##### length

`number`

#### Returns

`void`

***

### writeBuffer()

> **writeBuffer**(`buffer`): `void`

Defined in: [encode-stream.ts:34](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L34)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`void`

***

### writeInt24BE()

> **writeInt24BE**(`val`): `void`

Defined in: [encode-stream.ts:83](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L83)

#### Parameters

##### val

`number`

#### Returns

`void`

***

### writeInt24LE()

> **writeInt24LE**(`val`): `void`

Defined in: [encode-stream.ts:91](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L91)

#### Parameters

##### val

`number`

#### Returns

`void`

***

### writeString()

> **writeString**(`string`, `encoding`): `void`

Defined in: [encode-stream.ts:40](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L40)

#### Parameters

##### string

`string`

##### encoding

`string` = `"ascii"`

#### Returns

`void`

***

### writeUInt24BE()

> **writeUInt24BE**(`val`): `void`

Defined in: [encode-stream.ts:69](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L69)

#### Parameters

##### val

`number`

#### Returns

`void`

***

### writeUInt24LE()

> **writeUInt24LE**(`val`): `void`

Defined in: [encode-stream.ts:76](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/encode-stream.ts#L76)

#### Parameters

##### val

`number`

#### Returns

`void`
