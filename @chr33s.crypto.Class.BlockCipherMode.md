[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / BlockCipherMode

# Abstract Class: BlockCipherMode

Defined in: [cipher-core.ts:167](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L167)

Abstract base block cipher mode template.

## Extended by

- [`CBC`](../wiki/@chr33s.crypto.Class.CBC)

## Implements

- `BlockCipherModeProcessor`

## Constructors

### Constructor

> **new BlockCipherMode**(): `BlockCipherMode`

#### Returns

`BlockCipherMode`

## Properties

### \_cipher

> `protected` **\_cipher**: [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

Defined in: [cipher-core.ts:168](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L168)

***

### \_iv?

> `protected` `optional` **\_iv**: `number`[]

Defined in: [cipher-core.ts:169](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L169)

***

### Decryptor()

> `static` **Decryptor**: () => `BlockCipherMode`

Defined in: [cipher-core.ts:172](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L172)

#### Returns

`BlockCipherMode`

***

### Encryptor()

> `static` **Encryptor**: () => `BlockCipherMode`

Defined in: [cipher-core.ts:171](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L171)

#### Returns

`BlockCipherMode`

## Methods

### init()

> **init**(`cipher`, `iv?`): `void`

Defined in: [cipher-core.ts:186](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L186)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

`void`

#### Implementation of

`BlockCipherModeProcessor.init`

***

### processBlock()

> `abstract` **processBlock**(`words`, `offset`): `void`

Defined in: [cipher-core.ts:191](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L191)

#### Parameters

##### words

`number`[]

##### offset

`number`

#### Returns

`void`

#### Implementation of

`BlockCipherModeProcessor.processBlock`

***

### createDecryptor()

> `static` **createDecryptor**(`cipher`, `iv?`): `BlockCipherMode`

Defined in: [cipher-core.ts:180](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L180)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

`BlockCipherMode`

***

### createEncryptor()

> `static` **createEncryptor**(`cipher`, `iv?`): `BlockCipherMode`

Defined in: [cipher-core.ts:174](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L174)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

`BlockCipherMode`
