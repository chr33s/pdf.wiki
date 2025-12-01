[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / CipherParams

# Class: CipherParams

Defined in: [cipher-core.ts:375](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L375)

A collection of cipher parameters.

## Constructors

### Constructor

> **new CipherParams**(`cipherParams?`): `CipherParams`

Defined in: [cipher-core.ts:386](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L386)

#### Parameters

##### cipherParams?

`Partial`\<`CipherParams`\>

#### Returns

`CipherParams`

## Properties

### algorithm?

> `optional` **algorithm**: *typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

Defined in: [cipher-core.ts:380](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L380)

***

### blockSize?

> `optional` **blockSize**: `number`

Defined in: [cipher-core.ts:383](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L383)

***

### ciphertext?

> `optional` **ciphertext**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:376](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L376)

***

### formatter?

> `optional` **formatter**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

Defined in: [cipher-core.ts:384](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L384)

***

### iv?

> `optional` **iv**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:378](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L378)

***

### key?

> `optional` **key**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:377](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L377)

***

### mode?

> `optional` **mode**: *typeof* [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

Defined in: [cipher-core.ts:381](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L381)

***

### padding?

> `optional` **padding**: [`Padding`](../wiki/Crypto.Interface.Padding)

Defined in: [cipher-core.ts:382](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L382)

***

### salt?

> `optional` **salt**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:379](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L379)

## Methods

### toString()

> **toString**(`formatter?`): `string`

Defined in: [cipher-core.ts:399](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L399)

Converts this cipher params object to a string.

#### Parameters

##### formatter?

[`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

#### Returns

`string`

***

### create()

> `static` **create**(`cipherParams?`): `CipherParams`

Defined in: [cipher-core.ts:392](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L392)

#### Parameters

##### cipherParams?

`Partial`\<`CipherParams`\>

#### Returns

`CipherParams`
