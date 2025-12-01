[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / RC4DropConfig

# Interface: RC4DropConfig

Defined in: [rc4.ts:89](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L89)

Configuration options for RC4Drop cipher.

## Extends

- [`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### drop?

> `optional` **drop**: `number`

Defined in: [rc4.ts:93](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/rc4.ts#L93)

The number of keystream words to drop. Default 192

***

### format?

> `optional` **format**: [`CipherFormat`](../wiki/@chr33s.crypto.Interface.CipherFormat)

Defined in: [cipher-core.ts:26](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L26)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`format`](../wiki/@chr33s.crypto.Interface.CipherConfig#format)

***

### hasher?

> `optional` **hasher**: `unknown`

Defined in: [cipher-core.ts:28](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L28)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`hasher`](../wiki/@chr33s.crypto.Interface.CipherConfig#hasher)

***

### iv?

> `optional` **iv**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:23](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L23)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`iv`](../wiki/@chr33s.crypto.Interface.CipherConfig#iv)

***

### kdf?

> `optional` **kdf**: [`KDF`](../wiki/@chr33s.crypto.Interface.KDF)

Defined in: [cipher-core.ts:27](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L27)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`kdf`](../wiki/@chr33s.crypto.Interface.CipherConfig#kdf)

***

### mode?

> `optional` **mode**: `BlockCipherModeFactory` \| *typeof* [`CBC`](../wiki/@chr33s.crypto.Class.CBC)

Defined in: [cipher-core.ts:24](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L24)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`mode`](../wiki/@chr33s.crypto.Interface.CipherConfig#mode)

***

### padding?

> `optional` **padding**: [`Padding`](../wiki/@chr33s.crypto.Interface.Padding)

Defined in: [cipher-core.ts:25](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L25)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`padding`](../wiki/@chr33s.crypto.Interface.CipherConfig#padding)

***

### salt?

> `optional` **salt**: `string` \| [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:29](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L29)

#### Inherited from

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig).[`salt`](../wiki/@chr33s.crypto.Interface.CipherConfig#salt)
