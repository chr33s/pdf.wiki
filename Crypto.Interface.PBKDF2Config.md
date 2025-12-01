[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / PBKDF2Config

# Interface: PBKDF2Config

Defined in: [pbkdf2.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L11)

Configuration options for PBKDF2.

## Properties

### hasher?

> `optional` **hasher**: [`HasherClass`](../wiki/Crypto.TypeAlias.HasherClass)

Defined in: [pbkdf2.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L19)

The hasher to use. Default: SHA256

***

### iterations?

> `optional` **iterations**: `number`

Defined in: [pbkdf2.ts:23](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L23)

The number of iterations to perform. Default: 250000

***

### keySize?

> `optional` **keySize**: `number`

Defined in: [pbkdf2.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L15)

The key size in words to generate. Default: 4 (128 bits)
