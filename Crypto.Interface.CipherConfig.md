[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / CipherConfig

# Interface: CipherConfig

Defined in: [cipher-core.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L22)

Cipher configuration

## Extends

- [`ConfigObject`](../wiki/Crypto.Interface.ConfigObject)

## Extended by

- [`RC4DropConfig`](../wiki/Crypto.Interface.RC4DropConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### format?

> `optional` **format**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

Defined in: [cipher-core.ts:26](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L26)

***

### hasher?

> `optional` **hasher**: `unknown`

Defined in: [cipher-core.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L28)

***

### iv?

> `optional` **iv**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:23](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L23)

***

### kdf?

> `optional` **kdf**: [`KDF`](../wiki/Crypto.Interface.KDF)

Defined in: [cipher-core.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L27)

***

### mode?

> `optional` **mode**: `BlockCipherModeFactory` \| *typeof* [`CBC`](../wiki/Crypto.Class.CBC)

Defined in: [cipher-core.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L24)

***

### padding?

> `optional` **padding**: [`Padding`](../wiki/Crypto.Interface.Padding)

Defined in: [cipher-core.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L25)

***

### salt?

> `optional` **salt**: `string` \| [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L29)
