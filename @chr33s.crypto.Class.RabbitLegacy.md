[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / RabbitLegacy

# Class: RabbitLegacy

Defined in: [rabbit-legacy.ts:23](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L23)

Rabbit stream cipher algorithm (legacy version).

This is a legacy version that neglected to convert the key to little-endian.
This error doesn't affect the cipher's security,
but it does affect its compatibility with other implementations.

## Extends

- [`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher)

## Constructors

### Constructor

> **new RabbitLegacy**(`xformMode`, `key`, `cfg?`): `RabbitLegacy`

Defined in: [rabbit-legacy.ts:32](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L32)

#### Parameters

##### xformMode

`number`

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

`RabbitLegacy`

#### Overrides

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`constructor`](../wiki/@chr33s.crypto.Class.StreamCipher#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L263)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_data`](../wiki/@chr33s.crypto.Class.StreamCipher#_data)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L353)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_minBufferSize`](../wiki/@chr33s.crypto.Class.StreamCipher#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L264)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_nDataBytes`](../wiki/@chr33s.crypto.Class.StreamCipher#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [rabbit-legacy.ts:26](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L26)

#### Overrides

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`blockSize`](../wiki/@chr33s.crypto.Class.StreamCipher#blocksize)

***

### cfg

> **cfg**: [`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

Defined in: [cipher-core.ts:68](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L68)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`cfg`](../wiki/@chr33s.crypto.Class.StreamCipher#cfg)

***

### \_DEC\_XFORM\_MODE

> `static` **\_DEC\_XFORM\_MODE**: `number` = `2`

Defined in: [cipher-core.ts:66](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L66)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_DEC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.StreamCipher#_dec_xform_mode)

***

### \_ENC\_XFORM\_MODE

> `static` **\_ENC\_XFORM\_MODE**: `number` = `1`

Defined in: [cipher-core.ts:65](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L65)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_ENC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.StreamCipher#_enc_xform_mode)

***

### ivSize

> `static` **ivSize**: `number`

Defined in: [rabbit-legacy.ts:25](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L25)

#### Overrides

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`ivSize`](../wiki/@chr33s.crypto.Class.StreamCipher#ivsize)

***

### keySize

> `static` **keySize**: `number`

Defined in: [rabbit-legacy.ts:24](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L24)

#### Overrides

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`keySize`](../wiki/@chr33s.crypto.Class.StreamCipher#keysize)

## Accessors

### \_key

#### Get Signature

> **get** `protected` **\_key**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:79](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L79)

##### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_key`](../wiki/@chr33s.crypto.Class.StreamCipher#_key)

***

### \_xformMode

#### Get Signature

> **get** `protected` **\_xformMode**(): `number`

Defined in: [cipher-core.ts:75](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L75)

##### Returns

`number`

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_xformMode`](../wiki/@chr33s.crypto.Class.StreamCipher#_xformmode)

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

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_append`](../wiki/@chr33s.crypto.Class.StreamCipher#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:149](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L149)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_doFinalize`](../wiki/@chr33s.crypto.Class.StreamCipher#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [rabbit-legacy.ts:111](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L111)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Overrides

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_doProcessBlock`](../wiki/@chr33s.crypto.Class.StreamCipher#_doprocessblock)

***

### \_doReset()

> `protected` **\_doReset**(): `void`

Defined in: [rabbit-legacy.ts:37](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rabbit-legacy.ts#L37)

#### Returns

`void`

#### Overrides

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_doReset`](../wiki/@chr33s.crypto.Class.StreamCipher#_doreset)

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

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`_process`](../wiki/@chr33s.crypto.Class.StreamCipher#_process)

***

### clone()

> **clone**(): [`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

[`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

The clone.

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`clone`](../wiki/@chr33s.crypto.Class.StreamCipher#clone)

***

### finalize()

> **finalize**(`dataUpdate?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:132](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L132)

Finalizes the encryption or decryption process.

#### Parameters

##### dataUpdate?

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`finalize`](../wiki/@chr33s.crypto.Class.StreamCipher#finalize)

***

### process()

> **process**(`dataUpdate`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:124](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L124)

Adds data to be encrypted or decrypted.

#### Parameters

##### dataUpdate

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`process`](../wiki/@chr33s.crypto.Class.StreamCipher#process)

***

### reset()

> **reset**(): `void`

Defined in: [cipher-core.ts:116](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L116)

Resets this cipher to its initial state.

#### Returns

`void`

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`reset`](../wiki/@chr33s.crypto.Class.StreamCipher#reset)

***

### createDecryptor()

> `static` **createDecryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:97](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L97)

Creates this cipher in decryption mode.

#### Type Parameters

##### T

`T` *extends* [`Cipher`](../wiki/@chr33s.crypto.Class.Cipher)

#### Parameters

##### this

(`xformMode`, `key`, `cfg?`) => `T`

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

`T`

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`createDecryptor`](../wiki/@chr33s.crypto.Class.StreamCipher#createdecryptor)

***

### createEncryptor()

> `static` **createEncryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:86](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L86)

Creates this cipher in encryption mode.

#### Type Parameters

##### T

`T` *extends* [`Cipher`](../wiki/@chr33s.crypto.Class.Cipher)

#### Parameters

##### this

(`xformMode`, `key`, `cfg?`) => `T`

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

`T`

#### Inherited from

[`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher).[`createEncryptor`](../wiki/@chr33s.crypto.Class.StreamCipher#createencryptor)
