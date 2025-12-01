[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / BlockCipher

# Abstract Class: BlockCipher

Defined in: [cipher-core.ts:317](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L317)

Abstract base block cipher template.

## Extends

- [`Cipher`](../wiki/Crypto.Class.Cipher)

## Extended by

- [`AES`](../wiki/Crypto.Class.AES)
- [`Blowfish`](../wiki/Crypto.Class.Blowfish)
- [`DES`](../wiki/Crypto.Class.DES)
- [`TripleDES`](../wiki/Crypto.Class.TripleDES)

## Constructors

### Constructor

> **new BlockCipher**(`xformMode`, `key`, `cfg?`): `BlockCipher`

Defined in: [cipher-core.ts:324](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L324)

#### Parameters

##### xformMode

`number`

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

`BlockCipher`

#### Overrides

[`Cipher`](../wiki/Crypto.Class.Cipher).[`constructor`](../wiki/Crypto.Class.Cipher#constructor)

## Properties

### \_data

> `protected` **\_data**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [core.ts:263](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L263)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_data`](../wiki/Crypto.Class.Cipher#_data)

***

### \_minBufferSize

> `protected` **\_minBufferSize**: `number` = `0`

Defined in: [core.ts:353](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L353)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_minBufferSize`](../wiki/Crypto.Class.Cipher#_minbuffersize)

***

### \_nDataBytes

> `protected` **\_nDataBytes**: `number` = `0`

Defined in: [core.ts:264](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L264)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_nDataBytes`](../wiki/Crypto.Class.Cipher#_ndatabytes)

***

### blockSize

> **blockSize**: `number`

Defined in: [cipher-core.ts:318](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L318)

#### Overrides

[`Cipher`](../wiki/Crypto.Class.Cipher).[`blockSize`](../wiki/Crypto.Class.Cipher#blocksize)

***

### cfg

> **cfg**: [`CipherConfig`](../wiki/Crypto.Interface.CipherConfig) & `object`

Defined in: [cipher-core.ts:320](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L320)

#### Type Declaration

##### mode

> **mode**: `BlockCipherModeFactory`

##### padding

> **padding**: [`Padding`](../wiki/Crypto.Interface.Padding)

#### Overrides

[`Cipher`](../wiki/Crypto.Class.Cipher).[`cfg`](../wiki/Crypto.Class.Cipher#cfg)

***

### \_DEC\_XFORM\_MODE

> `static` **\_DEC\_XFORM\_MODE**: `number` = `2`

Defined in: [cipher-core.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L66)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_DEC_XFORM_MODE`](../wiki/Crypto.Class.Cipher#_dec_xform_mode)

***

### \_ENC\_XFORM\_MODE

> `static` **\_ENC\_XFORM\_MODE**: `number` = `1`

Defined in: [cipher-core.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L65)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_ENC_XFORM_MODE`](../wiki/Crypto.Class.Cipher#_enc_xform_mode)

***

### ivSize

> `static` **ivSize**: `number`

Defined in: [cipher-core.ts:73](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L73)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`ivSize`](../wiki/Crypto.Class.Cipher#ivsize)

***

### keySize

> `static` **keySize**: `number`

Defined in: [cipher-core.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L72)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`keySize`](../wiki/Crypto.Class.Cipher#keysize)

## Accessors

### \_key

#### Get Signature

> **get** `protected` **\_key**(): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:79](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L79)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_key`](../wiki/Crypto.Class.Cipher#_key)

***

### \_xformMode

#### Get Signature

> **get** `protected` **\_xformMode**(): `number`

Defined in: [cipher-core.ts:75](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L75)

##### Returns

`number`

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_xformMode`](../wiki/Crypto.Class.Cipher#_xformmode)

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

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_append`](../wiki/Crypto.Class.Cipher#_append)

***

### \_doFinalize()

> `protected` **\_doFinalize**(): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:355](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L355)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Overrides

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_doFinalize`](../wiki/Crypto.Class.Cipher#_dofinalize)

***

### \_doProcessBlock()

> `protected` **\_doProcessBlock**(`words`, `offset`): `void`

Defined in: [cipher-core.ts:351](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L351)

Process a block of data. Must be implemented by subclass.

#### Parameters

##### words

`number`[]

##### offset

`number`

#### Returns

`void`

#### Overrides

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_doProcessBlock`](../wiki/Crypto.Class.Cipher#_doprocessblock)

***

### \_doReset()

> `abstract` `protected` **\_doReset**(): `void`

Defined in: [cipher-core.ts:139](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L139)

#### Returns

`void`

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_doReset`](../wiki/Crypto.Class.Cipher#_doreset)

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

[`Cipher`](../wiki/Crypto.Class.Cipher).[`_process`](../wiki/Crypto.Class.Cipher#_process)

***

### clone()

> **clone**(): [`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

Defined in: [core.ts:344](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/core.ts#L344)

Creates a copy of this object.

#### Returns

[`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

The clone.

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`clone`](../wiki/Crypto.Class.Cipher#clone)

***

### decryptBlock()

> `abstract` **decryptBlock**(`M`, `offset`): `void`

Defined in: [cipher-core.ts:369](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L369)

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

***

### encryptBlock()

> `abstract` **encryptBlock**(`M`, `offset`): `void`

Defined in: [cipher-core.ts:368](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L368)

#### Parameters

##### M

`number`[]

##### offset

`number`

#### Returns

`void`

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

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`finalize`](../wiki/Crypto.Class.Cipher#finalize)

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

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`process`](../wiki/Crypto.Class.Cipher#process)

***

### reset()

> **reset**(): `void`

Defined in: [cipher-core.ts:332](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L332)

Resets this cipher to its initial state.

#### Returns

`void`

#### Overrides

[`Cipher`](../wiki/Crypto.Class.Cipher).[`reset`](../wiki/Crypto.Class.Cipher#reset)

***

### createDecryptor()

> `static` **createDecryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:97](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L97)

Creates this cipher in decryption mode.

#### Type Parameters

##### T

`T` *extends* [`Cipher`](../wiki/Crypto.Class.Cipher)

#### Parameters

##### this

(`xformMode`, `key`, `cfg?`) => `T`

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

`T`

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`createDecryptor`](../wiki/Crypto.Class.Cipher#createdecryptor)

***

### createEncryptor()

> `static` **createEncryptor**\<`T`\>(`this`, `key`, `cfg?`): `T`

Defined in: [cipher-core.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L86)

Creates this cipher in encryption mode.

#### Type Parameters

##### T

`T` *extends* [`Cipher`](../wiki/Crypto.Class.Cipher)

#### Parameters

##### this

(`xformMode`, `key`, `cfg?`) => `T`

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

`T`

#### Inherited from

[`Cipher`](../wiki/Crypto.Class.Cipher).[`createEncryptor`](../wiki/Crypto.Class.Cipher#createencryptor)
