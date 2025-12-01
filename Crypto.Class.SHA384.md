[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / SHA384

# Class: SHA384

Defined in: [sha384.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha384.ts#L27)

SHA-384 hash algorithm.

## Extends

- [`SHA512`](../wiki/Crypto.Class.SHA512)

## Constructors

### Constructor

> **new SHA384**(`cfg?`): `SHA384`

Defined in: [sha384.ts:32](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha384.ts#L32)

#### Parameters

##### cfg?

[`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

#### Returns

`SHA384`

#### Overrides

[`SHA512`](../wiki/Crypto.Class.SHA512).[`constructor`](../wiki/Crypto.Class.SHA512#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L263)

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_data`](../wiki/Crypto.Class.SHA512#_data)

***

### \_hash

> `protected` **\_hash**: [`X64WordArray`](../wiki/Crypto.Class.X64WordArray)

Defined in: [sha512.ts:121](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha512.ts#L121)

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_hash`](../wiki/Crypto.Class.SHA512#_hash)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L353)

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_minBufferSize`](../wiki/Crypto.Class.SHA512#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L264)

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_nDataBytes`](../wiki/Crypto.Class.SHA512#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [sha512.ts:123](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha512.ts#L123)

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`blockSize`](../wiki/Crypto.Class.SHA512#blocksize)

***

### cfg

> **cfg**: [`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

Defined in: [core.ts:372](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L372)

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`cfg`](../wiki/Crypto.Class.SHA512#cfg)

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

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_append`](../wiki/Crypto.Class.SHA512#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [sha384.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha384.ts#L36)

Finalize hook for concrete implementations.

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Overrides

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_doFinalize`](../wiki/Crypto.Class.SHA512#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [sha512.ts:134](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha512.ts#L134)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_doProcessBlock`](../wiki/Crypto.Class.SHA512#_doprocessblock)

***

### \_doReset()

> `protected` **\_doReset**(): `void`

Defined in: [sha512.ts:130](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha512.ts#L130)

Reset hook for concrete implementations.

#### Returns

`void`

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_doReset`](../wiki/Crypto.Class.SHA512#_doreset)

***

### \_getInitialHash()

> `protected` **\_getInitialHash**(): [`X64WordArray`](../wiki/Crypto.Class.X64WordArray)

Defined in: [sha384.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha384.ts#L28)

Initial hash values - can be overridden by subclasses

#### Returns

[`X64WordArray`](../wiki/Crypto.Class.X64WordArray)

#### Overrides

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_getInitialHash`](../wiki/Crypto.Class.SHA512#_getinitialhash)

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

[`SHA512`](../wiki/Crypto.Class.SHA512).[`_process`](../wiki/Crypto.Class.SHA512#_process)

***

### clone()

> **clone**(): [`SHA512`](../wiki/Crypto.Class.SHA512)

Defined in: [sha512.ts:316](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha512.ts#L316)

Creates a copy of this object.

#### Returns

[`SHA512`](../wiki/Crypto.Class.SHA512)

The clone.

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`clone`](../wiki/Crypto.Class.SHA512#clone)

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

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`finalize`](../wiki/Crypto.Class.SHA512#finalize)

***

### reset()

> **reset**(): `void`

Defined in: [core.ts:388](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L388)

Resets this hasher to its initial state.

#### Returns

`void`

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`reset`](../wiki/Crypto.Class.SHA512#reset)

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

#### Inherited from

[`SHA512`](../wiki/Crypto.Class.SHA512).[`update`](../wiki/Crypto.Class.SHA512#update)
