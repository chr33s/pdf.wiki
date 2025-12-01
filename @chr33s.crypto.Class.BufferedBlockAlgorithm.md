[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / BufferedBlockAlgorithm

# Abstract Class: BufferedBlockAlgorithm

Defined in: [core.ts:262](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L262)

Abstract buffered block algorithm template.

## Extended by

- [`Hasher`](../wiki/@chr33s.crypto.Class.Hasher)
- [`Cipher`](../wiki/@chr33s.crypto.Class.Cipher)

## Constructors

### Constructor

> **new BufferedBlockAlgorithm**(): `BufferedBlockAlgorithm`

#### Returns

`BufferedBlockAlgorithm`

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L263)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L353)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L264)

***

### blockSize

> **blockSize**: `number` = `16`

Defined in: [core.ts:266](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L266)

## Methods

### \_append()

> `protected` **\_append**(`data`): `void`

Defined in: [core.ts:281](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L281)

Adds new data to this block algorithm's buffer.

#### Parameters

##### data

The data to append. Strings are converted to a WordArray using UTF-8.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

`void`

***

### \_doProcessBlock()

> `abstract` `protected` **\_doProcessBlock**(`words`, `offset`): `void`

Defined in: [core.ts:358](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L358)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### words

`number`[]

##### offset

`number`

#### Returns

`void`

***

### \_process()

> `protected` **\_process**(`doFlush?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:298](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L298)

Processes available data blocks.

#### Parameters

##### doFlush?

`boolean`

Whether all blocks and partial blocks should be processed.

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The processed data.

***

### clone()

> **clone**(): `BufferedBlockAlgorithm`

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

`BufferedBlockAlgorithm`

The clone.

***

### reset()

> **reset**(): `void`

Defined in: [core.ts:271](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L271)

Resets this block algorithm's data buffer to its initial state.

#### Returns

`void`
