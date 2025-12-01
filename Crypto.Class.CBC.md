[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / CBC

# Class: CBC

Defined in: [cipher-core.ts:274](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L274)

Cipher Block Chaining mode.

## Extends

- [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

## Constructors

### Constructor

> **new CBC**(): `CBC`

#### Returns

`CBC`

#### Inherited from

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`constructor`](../wiki/Crypto.Class.BlockCipherMode#constructor)

## Properties

### \_cipher

> `protected` **\_cipher**: [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

Defined in: [cipher-core.ts:168](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L168)

#### Inherited from

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`_cipher`](../wiki/Crypto.Class.BlockCipherMode#_cipher)

***

### \_iv?

> `protected` `optional` **\_iv**: `number`[]

Defined in: [cipher-core.ts:169](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L169)

#### Inherited from

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`_iv`](../wiki/Crypto.Class.BlockCipherMode#_iv)

***

### Decryptor()

> `static` **Decryptor**: () => [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:276](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L276)

#### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### Overrides

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`Decryptor`](../wiki/Crypto.Class.BlockCipherMode#decryptor)

***

### Encryptor()

> `static` **Encryptor**: () => [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:275](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L275)

#### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### Overrides

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`Encryptor`](../wiki/Crypto.Class.BlockCipherMode#encryptor)

## Methods

### init()

> **init**(`cipher`, `iv?`): `void`

Defined in: [cipher-core.ts:186](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L186)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

`void`

#### Inherited from

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`init`](../wiki/Crypto.Class.BlockCipherMode#init)

***

### processBlock()

> **processBlock**(`_words`, `_offset`): `void`

Defined in: [cipher-core.ts:278](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L278)

#### Parameters

##### \_words

`number`[]

##### \_offset

`number`

#### Returns

`void`

#### Overrides

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`processBlock`](../wiki/Crypto.Class.BlockCipherMode#processblock)

***

### createDecryptor()

> `static` **createDecryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:180](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L180)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### Inherited from

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`createDecryptor`](../wiki/Crypto.Class.BlockCipherMode#createdecryptor)

***

### createEncryptor()

> `static` **createEncryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:174](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L174)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### Inherited from

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode).[`createEncryptor`](../wiki/Crypto.Class.BlockCipherMode#createencryptor)
