[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / PBKDF2Config

# Interface: PBKDF2Config

Defined in: [pbkdf2.ts:11](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L11)

Configuration options for PBKDF2.

## Properties

### hasher?

> `optional` **hasher**: [`HasherClass`](../wiki/@chr33s.crypto.TypeAlias.HasherClass)

Defined in: [pbkdf2.ts:19](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L19)

The hasher to use. Default: SHA256

***

### iterations?

> `optional` **iterations**: `number`

Defined in: [pbkdf2.ts:23](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L23)

The number of iterations to perform. Default: 250000

***

### keySize?

> `optional` **keySize**: `number`

Defined in: [pbkdf2.ts:15](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L15)

The key size in words to generate. Default: 4 (128 bits)
