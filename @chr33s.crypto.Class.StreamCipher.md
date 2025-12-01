[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / StreamCipher

# Abstract Class: StreamCipher

Defined in: [cipher-core.ts:146](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L146)

Abstract base stream cipher template.

## Extends

- [`Cipher`](../wiki/@chr33s.crypto.Class.Cipher)

## Extended by

- [`RabbitLegacy`](../wiki/@chr33s.crypto.Class.RabbitLegacy)
- [`Rabbit`](../wiki/@chr33s.crypto.Class.Rabbit)
- [`RC4`](../wiki/@chr33s.crypto.Class.RC4)

## Constructors

### Constructor

> **new StreamCipher**(`xformMode`, `key`, `cfg?`): `StreamCipher`

Defined in: [cipher-core.ts:105](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L105)

#### Parameters

##### xformMode

`number`

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

`StreamCipher`

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`constructor`](../wiki/@chr33s.crypto.Class.Cipher#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L263)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_data`](../wiki/@chr33s.crypto.Class.Cipher#_data)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L353)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_minBufferSize`](../wiki/@chr33s.crypto.Class.Cipher#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L264)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_nDataBytes`](../wiki/@chr33s.crypto.Class.Cipher#_ndatabytes)

***

### blockSize

> **blockSize**: `number` = `1`

Defined in: [cipher-core.ts:147](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L147)

#### Overrides

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`blockSize`](../wiki/@chr33s.crypto.Class.Cipher#blocksize)

***

### cfg

> **cfg**: [`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

Defined in: [cipher-core.ts:68](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L68)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`cfg`](../wiki/@chr33s.crypto.Class.Cipher#cfg)

***

### \_DEC\_XFORM\_MODE

> `static` **\_DEC\_XFORM\_MODE**: `number` = `2`

Defined in: [cipher-core.ts:66](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L66)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_DEC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.Cipher#_dec_xform_mode)

***

### \_ENC\_XFORM\_MODE

> `static` **\_ENC\_XFORM\_MODE**: `number` = `1`

Defined in: [cipher-core.ts:65](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L65)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_ENC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.Cipher#_enc_xform_mode)

***

### ivSize

> `static` **ivSize**: `number`

Defined in: [cipher-core.ts:73](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L73)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`ivSize`](../wiki/@chr33s.crypto.Class.Cipher#ivsize)

***

### keySize

> `static` **keySize**: `number`

Defined in: [cipher-core.ts:72](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L72)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`keySize`](../wiki/@chr33s.crypto.Class.Cipher#keysize)

## Accessors

### \_key

#### Get Signature

> **get** `protected` **\_key**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:79](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L79)

##### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_key`](../wiki/@chr33s.crypto.Class.Cipher#_key)

***

### \_xformMode

#### Get Signature

> **get** `protected` **\_xformMode**(): `number`

Defined in: [cipher-core.ts:75](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L75)

##### Returns

`number`

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_xformMode`](../wiki/@chr33s.crypto.Class.Cipher#_xformmode)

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

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_append`](../wiki/@chr33s.crypto.Class.Cipher#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:149](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L149)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Overrides

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_doFinalize`](../wiki/@chr33s.crypto.Class.Cipher#_dofinalize)

***

### \_doProcessBlock()

> `abstract` `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [cipher-core.ts:153](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L153)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Overrides

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_doProcessBlock`](../wiki/@chr33s.crypto.Class.Cipher#_doprocessblock)

***

### \_doReset()

> `abstract` `protected` **\_doReset**(): `void`

Defined in: [cipher-core.ts:139](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L139)

#### Returns

`void`

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_doReset`](../wiki/@chr33s.crypto.Class.Cipher#_doreset)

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

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`_process`](../wiki/@chr33s.crypto.Class.Cipher#_process)

***

### clone()

> **clone**(): [`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

[`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

The clone.

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`clone`](../wiki/@chr33s.crypto.Class.Cipher#clone)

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

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`finalize`](../wiki/@chr33s.crypto.Class.Cipher#finalize)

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

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`process`](../wiki/@chr33s.crypto.Class.Cipher#process)

***

### reset()

> **reset**(): `void`

Defined in: [cipher-core.ts:116](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L116)

Resets this cipher to its initial state.

#### Returns

`void`

#### Inherited from

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`reset`](../wiki/@chr33s.crypto.Class.Cipher#reset)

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

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`createDecryptor`](../wiki/@chr33s.crypto.Class.Cipher#createdecryptor)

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

[`Cipher`](../wiki/@chr33s.crypto.Class.Cipher).[`createEncryptor`](../wiki/@chr33s.crypto.Class.Cipher#createencryptor)
