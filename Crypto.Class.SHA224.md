[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / SHA224

# Class: SHA224

Defined in: [sha224.ts:18](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha224.ts#L18)

SHA-224 hash algorithm.
A truncated version of SHA-256.

## Extends

- [`SHA256`](../wiki/Crypto.Class.SHA256)

## Constructors

### Constructor

> **new SHA224**(`cfg?`): `SHA224`

Defined in: [sha224.ts:23](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha224.ts#L23)

#### Parameters

##### cfg?

[`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

#### Returns

`SHA224`

#### Overrides

[`SHA256`](../wiki/Crypto.Class.SHA256).[`constructor`](../wiki/Crypto.Class.SHA256#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L263)

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_data`](../wiki/Crypto.Class.SHA256#_data)

***

### \_hash

> `protected` **\_hash**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [sha256.ts:54](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha256.ts#L54)

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_hash`](../wiki/Crypto.Class.SHA256#_hash)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L353)

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_minBufferSize`](../wiki/Crypto.Class.SHA256#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L264)

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_nDataBytes`](../wiki/Crypto.Class.SHA256#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [core.ts:422](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L422)

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`blockSize`](../wiki/Crypto.Class.SHA256#blocksize)

***

### cfg

> **cfg**: [`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

Defined in: [core.ts:372](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L372)

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`cfg`](../wiki/Crypto.Class.SHA256#cfg)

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

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_append`](../wiki/Crypto.Class.SHA256#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [sha224.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha224.ts#L27)

Finalize hook for concrete implementations.

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Overrides

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_doFinalize`](../wiki/Crypto.Class.SHA256#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [sha256.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha256.ts#L65)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_doProcessBlock`](../wiki/Crypto.Class.SHA256#_doprocessblock)

***

### \_doReset()

> `protected` **\_doReset**(): `void`

Defined in: [sha256.ts:61](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha256.ts#L61)

Reset hook for concrete implementations.

#### Returns

`void`

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_doReset`](../wiki/Crypto.Class.SHA256#_doreset)

***

### \_getInitialHash()

> `protected` **\_getInitialHash**(): `number`[]

Defined in: [sha224.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha224.ts#L19)

Initial hash values - can be overridden by subclasses

#### Returns

`number`[]

#### Overrides

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_getInitialHash`](../wiki/Crypto.Class.SHA256#_getinitialhash)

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

[`SHA256`](../wiki/Crypto.Class.SHA256).[`_process`](../wiki/Crypto.Class.SHA256#_process)

***

### clone()

> **clone**(): [`SHA256`](../wiki/Crypto.Class.SHA256)

Defined in: [sha256.ts:142](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha256.ts#L142)

Creates a copy of this object.

#### Returns

[`SHA256`](../wiki/Crypto.Class.SHA256)

The clone.

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`clone`](../wiki/Crypto.Class.SHA256#clone)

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

[`SHA256`](../wiki/Crypto.Class.SHA256).[`finalize`](../wiki/Crypto.Class.SHA256#finalize)

***

### reset()

> **reset**(): `void`

Defined in: [core.ts:388](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L388)

Resets this hasher to its initial state.

#### Returns

`void`

#### Inherited from

[`SHA256`](../wiki/Crypto.Class.SHA256).[`reset`](../wiki/Crypto.Class.SHA256#reset)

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

[`SHA256`](../wiki/Crypto.Class.SHA256).[`update`](../wiki/Crypto.Class.SHA256#update)
