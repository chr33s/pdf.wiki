[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / SHA512

# Class: SHA512

Defined in: [sha512.ts:115](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L115)

SHA-512 hash algorithm.

## Extends

- [`Hasher`](../wiki/@chr33s.crypto.Class.Hasher)

## Extended by

- [`SHA384`](../wiki/@chr33s.crypto.Class.SHA384)

## Constructors

### Constructor

> **new SHA512**(`cfg?`): `SHA512`

Defined in: [sha512.ts:125](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L125)

#### Parameters

##### cfg?

[`HasherConfig`](../wiki/@chr33s.crypto.Interface.HasherConfig)

#### Returns

`SHA512`

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`constructor`](../wiki/@chr33s.crypto.Class.Hasher#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L263)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_data`](../wiki/@chr33s.crypto.Class.Hasher#_data)

***

### \_hash

> `protected` **\_hash**: [`X64WordArray`](../wiki/@chr33s.crypto.Class.X64WordArray)

Defined in: [sha512.ts:121](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L121)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L353)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_minBufferSize`](../wiki/@chr33s.crypto.Class.Hasher#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L264)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_nDataBytes`](../wiki/@chr33s.crypto.Class.Hasher#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [sha512.ts:123](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L123)

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`blockSize`](../wiki/@chr33s.crypto.Class.Hasher#blocksize)

***

### cfg

> **cfg**: [`HasherConfig`](../wiki/@chr33s.crypto.Interface.HasherConfig)

Defined in: [core.ts:372](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L372)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`cfg`](../wiki/@chr33s.crypto.Class.Hasher#cfg)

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

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_append`](../wiki/@chr33s.crypto.Class.Hasher#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [sha512.ts:298](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L298)

Finalize hook for concrete implementations.

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_doFinalize`](../wiki/@chr33s.crypto.Class.Hasher#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [sha512.ts:134](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L134)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_doProcessBlock`](../wiki/@chr33s.crypto.Class.Hasher#_doprocessblock)

***

### \_doReset()

> `protected` **\_doReset**(): `void`

Defined in: [sha512.ts:130](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L130)

Reset hook for concrete implementations.

#### Returns

`void`

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_doReset`](../wiki/@chr33s.crypto.Class.Hasher#_doreset)

***

### \_getInitialHash()

> `protected` **\_getInitialHash**(): [`X64WordArray`](../wiki/@chr33s.crypto.Class.X64WordArray)

Defined in: [sha512.ts:117](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L117)

Initial hash values - can be overridden by subclasses

#### Returns

[`X64WordArray`](../wiki/@chr33s.crypto.Class.X64WordArray)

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

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_process`](../wiki/@chr33s.crypto.Class.Hasher#_process)

***

### clone()

> **clone**(): `SHA512`

Defined in: [sha512.ts:316](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha512.ts#L316)

Creates a copy of this object.

#### Returns

`SHA512`

The clone.

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`clone`](../wiki/@chr33s.crypto.Class.Hasher#clone)

***

### finalize()

> **finalize**(`messageUpdate?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:412](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L412)

Finalizes the hash computation.
Note that the finalize operation is effectively a destructive, read-once operation.

#### Parameters

##### messageUpdate?

A final message update.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The hash.

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`finalize`](../wiki/@chr33s.crypto.Class.Hasher#finalize)

***

### reset()

> **reset**(): `void`

Defined in: [core.ts:388](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L388)

Resets this hasher to its initial state.

#### Returns

`void`

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`reset`](../wiki/@chr33s.crypto.Class.Hasher#reset)

***

### update()

> **update**(`messageUpdate`): `this`

Defined in: [core.ts:399](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L399)

Updates this hasher with a message.

#### Parameters

##### messageUpdate

The message to append.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

`this`

This hasher.

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`update`](../wiki/@chr33s.crypto.Class.Hasher#update)
