[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / RIPEMD160

# Class: RIPEMD160

Defined in: [ripemd160.ts:69](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L69)

RIPEMD160 hash algorithm.

## Extends

- [`Hasher`](../wiki/@chr33s.crypto.Class.Hasher)

## Constructors

### Constructor

> **new RIPEMD160**(`cfg?`): `RIPEMD160`

Defined in: [core.ts:379](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L379)

Initializes a newly created hasher.

#### Parameters

##### cfg?

[`HasherConfig`](../wiki/@chr33s.crypto.Interface.HasherConfig)

The configuration options to use for this hash computation.

#### Returns

`RIPEMD160`

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`constructor`](../wiki/@chr33s.crypto.Class.Hasher#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L263)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_data`](../wiki/@chr33s.crypto.Class.Hasher#_data)

***

### \_hash

> `protected` **\_hash**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [ripemd160.ts:70](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L70)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L353)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_minBufferSize`](../wiki/@chr33s.crypto.Class.Hasher#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L264)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_nDataBytes`](../wiki/@chr33s.crypto.Class.Hasher#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [core.ts:422](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L422)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`blockSize`](../wiki/@chr33s.crypto.Class.Hasher#blocksize)

***

### cfg

> **cfg**: [`HasherConfig`](../wiki/@chr33s.crypto.Interface.HasherConfig)

Defined in: [core.ts:372](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L372)

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`cfg`](../wiki/@chr33s.crypto.Class.Hasher#cfg)

## Methods

### \_append()

> `protected` **\_append**(`data`): `void`

Defined in: [core.ts:281](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L281)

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

Defined in: [ripemd160.ts:164](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L164)

Finalize hook for concrete implementations.

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_doFinalize`](../wiki/@chr33s.crypto.Class.Hasher#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [ripemd160.ts:78](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L78)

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

Defined in: [ripemd160.ts:74](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L74)

Reset hook for concrete implementations.

#### Returns

`void`

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`_doReset`](../wiki/@chr33s.crypto.Class.Hasher#_doreset)

***

### \_process()

> `protected` **\_process**(`doFlush?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:298](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L298)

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

> **clone**(): `RIPEMD160`

Defined in: [ripemd160.ts:197](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L197)

Creates a copy of this object.

#### Returns

`RIPEMD160`

The clone.

#### Overrides

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`clone`](../wiki/@chr33s.crypto.Class.Hasher#clone)

***

### finalize()

> **finalize**(`messageUpdate?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:412](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L412)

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

Defined in: [core.ts:388](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L388)

Resets this hasher to its initial state.

#### Returns

`void`

#### Inherited from

[`Hasher`](../wiki/@chr33s.crypto.Class.Hasher).[`reset`](../wiki/@chr33s.crypto.Class.Hasher#reset)

***

### update()

> **update**(`messageUpdate`): `this`

Defined in: [core.ts:399](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L399)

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
