[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / RC4DropConfig

# Interface: RC4DropConfig

Defined in: [rc4.ts:89](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/rc4.ts#L89)

Configuration options for RC4Drop cipher.

## Extends

- [`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### drop?

> `optional` **drop**: `number`

Defined in: [rc4.ts:93](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/rc4.ts#L93)

The number of keystream words to drop. Default 192

***

### format?

> `optional` **format**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

Defined in: [cipher-core.ts:26](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L26)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`format`](../wiki/Crypto.Interface.CipherConfig#format)

***

### hasher?

> `optional` **hasher**: `unknown`

Defined in: [cipher-core.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L28)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`hasher`](../wiki/Crypto.Interface.CipherConfig#hasher)

***

### iv?

> `optional` **iv**: [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:23](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L23)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`iv`](../wiki/Crypto.Interface.CipherConfig#iv)

***

### kdf?

> `optional` **kdf**: [`KDF`](../wiki/Crypto.Interface.KDF)

Defined in: [cipher-core.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L27)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`kdf`](../wiki/Crypto.Interface.CipherConfig#kdf)

***

### mode?

> `optional` **mode**: `BlockCipherModeFactory` \| *typeof* [`CBC`](../wiki/Crypto.Class.CBC)

Defined in: [cipher-core.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L24)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`mode`](../wiki/Crypto.Interface.CipherConfig#mode)

***

### padding?

> `optional` **padding**: [`Padding`](../wiki/Crypto.Interface.Padding)

Defined in: [cipher-core.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L25)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`padding`](../wiki/Crypto.Interface.CipherConfig#padding)

***

### salt?

> `optional` **salt**: `string` \| [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [cipher-core.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L29)

#### Inherited from

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig).[`salt`](../wiki/Crypto.Interface.CipherConfig#salt)
