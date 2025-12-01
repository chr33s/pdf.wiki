[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / TripleDES

# Class: TripleDES

Defined in: [tripledes.ts:706](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L706)

Triple-DES block cipher algorithm.

## Extends

- [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

## Constructors

### Constructor

> **new TripleDES**(`xformMode`, `key`, `cfg?`): `TripleDES`

Defined in: [tripledes.ts:715](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L715)

#### Parameters

##### xformMode

`number`

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

`TripleDES`

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`constructor`](../wiki/@chr33s.crypto.Class.BlockCipher#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L263)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_data`](../wiki/@chr33s.crypto.Class.BlockCipher#_data)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L353)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_minBufferSize`](../wiki/@chr33s.crypto.Class.BlockCipher#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L264)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_nDataBytes`](../wiki/@chr33s.crypto.Class.BlockCipher#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [tripledes.ts:709](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L709)

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`blockSize`](../wiki/@chr33s.crypto.Class.BlockCipher#blocksize)

***

### cfg

> **cfg**: [`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig) & `object`

Defined in: [cipher-core.ts:320](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L320)

#### Type Declaration

##### mode

> **mode**: `BlockCipherModeFactory`

##### padding

> **padding**: [`Padding`](../wiki/@chr33s.crypto.Interface.Padding)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`cfg`](../wiki/@chr33s.crypto.Class.BlockCipher#cfg)

***

### \_DEC\_XFORM\_MODE

> `static` **\_DEC\_XFORM\_MODE**: `number` = `2`

Defined in: [cipher-core.ts:66](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L66)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_DEC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.BlockCipher#_dec_xform_mode)

***

### \_ENC\_XFORM\_MODE

> `static` **\_ENC\_XFORM\_MODE**: `number` = `1`

Defined in: [cipher-core.ts:65](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L65)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_ENC_XFORM_MODE`](../wiki/@chr33s.crypto.Class.BlockCipher#_enc_xform_mode)

***

### ivSize

> `static` **ivSize**: `number`

Defined in: [tripledes.ts:708](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L708)

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`ivSize`](../wiki/@chr33s.crypto.Class.BlockCipher#ivsize)

***

### keySize

> `static` **keySize**: `number`

Defined in: [tripledes.ts:707](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L707)

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`keySize`](../wiki/@chr33s.crypto.Class.BlockCipher#keysize)

## Accessors

### \_key

#### Get Signature

> **get** `protected` **\_key**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:79](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L79)

##### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_key`](../wiki/@chr33s.crypto.Class.BlockCipher#_key)

***

### \_xformMode

#### Get Signature

> **get** `protected` **\_xformMode**(): `number`

Defined in: [cipher-core.ts:75](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L75)

##### Returns

`number`

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_xformMode`](../wiki/@chr33s.crypto.Class.BlockCipher#_xformmode)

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

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_append`](../wiki/@chr33s.crypto.Class.BlockCipher#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:355](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L355)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_doFinalize`](../wiki/@chr33s.crypto.Class.BlockCipher#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`words`, `offset`): `void`

Defined in: [cipher-core.ts:351](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L351)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### words

`number`[]

##### offset

`number`

#### Returns

`void`

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_doProcessBlock`](../wiki/@chr33s.crypto.Class.BlockCipher#_doprocessblock)

***

### \_doReset()

> `protected` **\_doReset**(): `void`

Defined in: [tripledes.ts:720](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L720)

#### Returns

`void`

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_doReset`](../wiki/@chr33s.crypto.Class.BlockCipher#_doreset)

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

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`_process`](../wiki/@chr33s.crypto.Class.BlockCipher#_process)

***

### clone()

> **clone**(): [`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

[`BufferedBlockAlgorithm`](../wiki/@chr33s.crypto.Class.BufferedBlockAlgorithm)

The clone.

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`clone`](../wiki/@chr33s.crypto.Class.BlockCipher#clone)

***

### decryptBlock()

> **decryptBlock**(`M`, `offset`): `void`

Defined in: [tripledes.ts:749](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L749)

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`decryptBlock`](../wiki/@chr33s.crypto.Class.BlockCipher#decryptblock)

***

### encryptBlock()

> **encryptBlock**(`M`, `offset`): `void`

Defined in: [tripledes.ts:743](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/tripledes.ts#L743)

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

#### Overrides

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`encryptBlock`](../wiki/@chr33s.crypto.Class.BlockCipher#encryptblock)

***

### finalize()

> **finalize**(`dataUpdate?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:132](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L132)

Finalizes the encryption or decryption process.

#### Parameters

##### dataUpdate?

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`finalize`](../wiki/@chr33s.crypto.Class.BlockCipher#finalize)

***

### process()

> **process**(`dataUpdate`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:124](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L124)

Adds data to be encrypted or decrypted.

#### Parameters

##### dataUpdate

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`process`](../wiki/@chr33s.crypto.Class.BlockCipher#process)

***

### reset()

> **reset**(): `void`

Defined in: [cipher-core.ts:332](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L332)

Resets this cipher to its initial state.

#### Returns

`void`

#### Inherited from

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`reset`](../wiki/@chr33s.crypto.Class.BlockCipher#reset)

***

### createDecryptor()

> `static` **createDecryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:97](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L97)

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

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`createDecryptor`](../wiki/@chr33s.crypto.Class.BlockCipher#createdecryptor)

***

### createEncryptor()

> `static` **createEncryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:86](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L86)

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

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher).[`createEncryptor`](../wiki/@chr33s.crypto.Class.BlockCipher#createencryptor)
