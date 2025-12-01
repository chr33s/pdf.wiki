[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CBC

# Class: CBC

Defined in: [cipher-core.ts:274](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L274)

Cipher Block Chaining mode.

## Extends

- [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

## Constructors

### Constructor

> **new CBC**(): `CBC`

#### Returns

`CBC`

#### Inherited from

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`constructor`](../wiki/@chr33s.crypto.Class.BlockCipherMode#constructor)

## Properties

### \_cipher

> `protected` **\_cipher**: [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

Defined in: [cipher-core.ts:168](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L168)

#### Inherited from

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`_cipher`](../wiki/@chr33s.crypto.Class.BlockCipherMode#_cipher)

***

### \_iv?

> `protected` `optional` **\_iv**: `number`[]

Defined in: [cipher-core.ts:169](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L169)

#### Inherited from

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`_iv`](../wiki/@chr33s.crypto.Class.BlockCipherMode#_iv)

***

### Decryptor()

> `static` **Decryptor**: () => [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:276](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L276)

#### Returns

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

#### Overrides

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`Decryptor`](../wiki/@chr33s.crypto.Class.BlockCipherMode#decryptor)

***

### Encryptor()

> `static` **Encryptor**: () => [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:275](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L275)

#### Returns

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

#### Overrides

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`Encryptor`](../wiki/@chr33s.crypto.Class.BlockCipherMode#encryptor)

## Methods

### init()

> **init**(`cipher`, `iv?`): `void`

Defined in: [cipher-core.ts:186](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L186)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

`void`

#### Inherited from

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`init`](../wiki/@chr33s.crypto.Class.BlockCipherMode#init)

***

### processBlock()

> **processBlock**(`_words`, `_offset`): `void`

Defined in: [cipher-core.ts:278](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L278)

#### Parameters

##### \_words

`number`[]

##### \_offset

`number`

#### Returns

`void`

#### Overrides

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`processBlock`](../wiki/@chr33s.crypto.Class.BlockCipherMode#processblock)

***

### createDecryptor()

> `static` **createDecryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:180](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L180)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

#### Inherited from

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`createDecryptor`](../wiki/@chr33s.crypto.Class.BlockCipherMode#createdecryptor)

***

### createEncryptor()

> `static` **createEncryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:174](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L174)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

#### Inherited from

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode).[`createEncryptor`](../wiki/@chr33s.crypto.Class.BlockCipherMode#createencryptor)
