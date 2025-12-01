[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / Hasher

# Abstract Class: Hasher

Defined in: [core.ts:371](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L371)

Abstract hasher template.

## Extends

- [`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

## Extended by

- [`MD5`](../wiki/Crypto.Class.MD5)
- [`RIPEMD160`](../wiki/Crypto.Class.RIPEMD160)
- [`SHA1`](../wiki/Crypto.Class.SHA1)
- [`SHA256`](../wiki/Crypto.Class.SHA256)
- [`SHA3`](../wiki/Crypto.Class.SHA3)
- [`SHA512`](../wiki/Crypto.Class.SHA512)

## Constructors

### Constructor

> **new Hasher**(`cfg?`): `Hasher`

Defined in: [core.ts:379](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L379)

Initializes a newly created hasher.

#### Parameters

##### cfg?

[`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

The configuration options to use for this hash computation.

#### Returns

`Hasher`

#### Overrides

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`constructor`](../wiki/Crypto.Class.BufferedBlockAlgorithm#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L263)

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`_data`](../wiki/Crypto.Class.BufferedBlockAlgorithm#_data)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L353)

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`_minBufferSize`](../wiki/Crypto.Class.BufferedBlockAlgorithm#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L264)

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`_nDataBytes`](../wiki/Crypto.Class.BufferedBlockAlgorithm#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [core.ts:422](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L422)

#### Overrides

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`blockSize`](../wiki/Crypto.Class.BufferedBlockAlgorithm#blocksize)

***

### cfg

> **cfg**: [`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

Defined in: [core.ts:372](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L372)

## Methods

### \_append()

> `protected` **\_append**(`data`): `void`

Defined in: [core.ts:281](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L281)

Adds new data to this block algorithm's buffer.

#### Parameters

##### data

The data to append. Strings are converted to a WordArray using UTF-8.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

`void`

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`_append`](../wiki/Crypto.Class.BufferedBlockAlgorithm#_append)

***

### \_doFinalize()

> `abstract` `protected` **\_doFinalize**(): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:432](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L432)

Finalize hook for concrete implementations.

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

***

### \_doProcessBlock()

> `abstract` `protected` **\_doProcessBlock**(`words`, `offset`): `void`

Defined in: [core.ts:358](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L358)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### words

`number`[]

##### offset

`number`

#### Returns

`void`

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`_doProcessBlock`](../wiki/Crypto.Class.BufferedBlockAlgorithm#_doprocessblock)

***

### \_doReset()

> `abstract` `protected` **\_doReset**(): `void`

Defined in: [core.ts:427](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L427)

Reset hook for concrete implementations.

#### Returns

`void`

***

### \_process()

> `protected` **\_process**(`doFlush?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:298](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L298)

Processes available data blocks.

#### Parameters

##### doFlush?

`boolean`

Whether all blocks and partial blocks should be processed.

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The processed data.

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`_process`](../wiki/Crypto.Class.BufferedBlockAlgorithm#_process)

***

### clone()

> **clone**(): [`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

The clone.

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`clone`](../wiki/Crypto.Class.BufferedBlockAlgorithm#clone)

***

### finalize()

> **finalize**(`messageUpdate?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:412](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L412)

Finalizes the hash computation.
Note that the finalize operation is effectively a destructive, read-once operation.

#### Parameters

##### messageUpdate?

A final message update.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The hash.

***

### reset()

> **reset**(): `void`

Defined in: [core.ts:388](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L388)

Resets this hasher to its initial state.

#### Returns

`void`

#### Overrides

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`reset`](../wiki/Crypto.Class.BufferedBlockAlgorithm#reset)

***

### update()

> **update**(`messageUpdate`): `this`

Defined in: [core.ts:399](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L399)

Updates this hasher with a message.

#### Parameters

##### messageUpdate

The message to append.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

`this`

This hasher.
