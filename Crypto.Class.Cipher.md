[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / Cipher

# Abstract Class: Cipher

Defined in: [cipher-core.ts:64](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L64)

Abstract base cipher template.

## Extends

- [`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

## Extended by

- [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)
- [`StreamCipher`](../wiki/Crypto.Class.StreamCipher)

## Constructors

### Constructor

> **new Cipher**(`xformMode`, `key`, `cfg?`): `Cipher`

Defined in: [cipher-core.ts:105](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L105)

#### Parameters

##### xformMode

`number`

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

`Cipher`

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

> **blockSize**: `number` = `16`

Defined in: [core.ts:266](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L266)

#### Inherited from

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`blockSize`](../wiki/Crypto.Class.BufferedBlockAlgorithm#blocksize)

***

### cfg

> **cfg**: [`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

Defined in: [cipher-core.ts:68](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L68)

***

### \_DEC\_XFORM\_MODE

> `static` **\_DEC\_XFORM\_MODE**: `number` = `2`

Defined in: [cipher-core.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L66)

***

### \_ENC\_XFORM\_MODE

> `static` **\_ENC\_XFORM\_MODE**: `number` = `1`

Defined in: [cipher-core.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L65)

***

### ivSize

> `static` **ivSize**: `number`

Defined in: [cipher-core.ts:73](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L73)

***

### keySize

> `static` **keySize**: `number`

Defined in: [cipher-core.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L72)

## Accessors

### \_key

#### Get Signature

> **get** `protected` **\_key**(): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:79](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L79)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

***

### \_xformMode

#### Get Signature

> **get** `protected` **\_xformMode**(): `number`

Defined in: [cipher-core.ts:75](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L75)

##### Returns

`number`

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

Defined in: [cipher-core.ts:140](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L140)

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

Defined in: [cipher-core.ts:139](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L139)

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

> **finalize**(`dataUpdate?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:132](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L132)

Finalizes the encryption or decryption process.

#### Parameters

##### dataUpdate?

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

***

### process()

> **process**(`dataUpdate`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:124](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L124)

Adds data to be encrypted or decrypted.

#### Parameters

##### dataUpdate

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

***

### reset()

> **reset**(): `void`

Defined in: [cipher-core.ts:116](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L116)

Resets this cipher to its initial state.

#### Returns

`void`

#### Overrides

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm).[`reset`](../wiki/Crypto.Class.BufferedBlockAlgorithm#reset)

***

### createDecryptor()

> `static` **createDecryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:97](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L97)

Creates this cipher in decryption mode.

#### Type Parameters

##### T

`T` *extends* `Cipher`

#### Parameters

##### this

(`xformMode`, `key`, `cfg?`) => `T`

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

`T`

***

### createEncryptor()

> `static` **createEncryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L86)

Creates this cipher in encryption mode.

#### Type Parameters

##### T

`T` *extends* `Cipher`

#### Parameters

##### this

(`xformMode`, `key`, `cfg?`) => `T`

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

`T`
