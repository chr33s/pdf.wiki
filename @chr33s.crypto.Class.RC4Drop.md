[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / RC4Drop

# Class: RC4Drop

Defined in: [rc4.ts:100](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L100)

Modified RC4 stream cipher algorithm.
This version drops initial keystream bytes to avoid known weaknesses.

## Extends

- [`RC4`](../wiki/@chr33s.crypto.Class.RC4)

## Constructors

### Constructor

> **new RC4Drop**(`xformMode`, `key`, `cfg`): `RC4Drop`

Defined in: [rc4.ts:103](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L103)

#### Parameters

##### xformMode

`number`

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg

[`RC4DropConfig`](../wiki/@chr33s.crypto.Interface.RC4DropConfig) = `{}`

#### Returns

`RC4Drop`

#### Overrides

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`constructor`](../wiki/@chr33s.crypto.Class.RC4#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L263)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_data`](../wiki/@chr33s.crypto.Class.RC4#_data)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L353)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_minBufferSize`](../wiki/@chr33s.crypto.Class.RC4#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L264)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_nDataBytes`](../wiki/@chr33s.crypto.Class.RC4#_ndatabytes)

***

### blockSize

> **blockSize**: `number` = `1`

Defined in: [cipher-core.ts:147](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L147)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`blockSize`](../wiki/@chr33s.crypto.Class.RC4#blocksize)

***

### cfg

> **cfg**: [`RC4DropConfig`](../wiki/@chr33s.crypto.Interface.RC4DropConfig)

Defined in: [rc4.ts:101](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L101)

#### Overrides

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`cfg`](../wiki/@chr33s.crypto.Class.RC4#cfg)

***

### \_DEC\_XFORM\_MODE

> `static` **\_DEC\_XFORM\_MODE**: `number` = `2`

Defined in: [cipher-core.ts:66](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L66)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_DEC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.RC4#_dec_xform_mode)

***

### \_ENC\_XFORM\_MODE

> `static` **\_ENC\_XFORM\_MODE**: `number` = `1`

Defined in: [cipher-core.ts:65](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L65)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_ENC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.RC4#_enc_xform_mode)

***

### ivSize

> `static` **ivSize**: `number` = `0`

Defined in: [rc4.ts:12](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L12)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`ivSize`](../wiki/@chr33s.crypto.Class.RC4#ivsize)

***

### keySize

> `static` **keySize**: `number`

Defined in: [rc4.ts:11](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L11)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`keySize`](../wiki/@chr33s.crypto.Class.RC4#keysize)

## Accessors

### \_key

#### Get Signature

> **get** `protected` **\_key**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:79](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L79)

##### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_key`](../wiki/@chr33s.crypto.Class.RC4#_key)

***

### \_xformMode

#### Get Signature

> **get** `protected` **\_xformMode**(): `number`

Defined in: [cipher-core.ts:75](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L75)

##### Returns

`number`

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_xformMode`](../wiki/@chr33s.crypto.Class.RC4#_xformmode)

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

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_append`](../wiki/@chr33s.crypto.Class.RC4#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:149](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L149)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_doFinalize`](../wiki/@chr33s.crypto.Class.RC4#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`M`, `offset`): `void`

Defined in: [rc4.ts:54](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L54)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_doProcessBlock`](../wiki/@chr33s.crypto.Class.RC4#_doprocessblock)

***

### \_doReset()

> `protected` **\_doReset**(): `void`

Defined in: [rc4.ts:110](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L110)

#### Returns

`void`

#### Overrides

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_doReset`](../wiki/@chr33s.crypto.Class.RC4#_doreset)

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

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`_process`](../wiki/@chr33s.crypto.Class.RC4#_process)

***

### clone()

> **clone**(): [`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

[`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

The clone.

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`clone`](../wiki/@chr33s.crypto.Class.RC4#clone)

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

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`finalize`](../wiki/@chr33s.crypto.Class.RC4#finalize)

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

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`process`](../wiki/@chr33s.crypto.Class.RC4#process)

***

### reset()

> **reset**(): `void`

Defined in: [cipher-core.ts:116](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L116)

Resets this cipher to its initial state.

#### Returns

`void`

#### Inherited from

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`reset`](../wiki/@chr33s.crypto.Class.RC4#reset)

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

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`createDecryptor`](../wiki/@chr33s.crypto.Class.RC4#createdecryptor)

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

[`RC4`](../wiki/@chr33s.crypto.Class.RC4).[`createEncryptor`](../wiki/@chr33s.crypto.Class.RC4#createencryptor)
