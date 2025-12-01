[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CipherConfig

# Interface: CipherConfig

Defined in: [cipher-core.ts:22](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L22)

Cipher configuration

## Extends

- [`ConfigObject`](../wiki/@chr33s.crypto.Interface.ConfigObject)

## Extended by

- [`RC4DropConfig`](../wiki/@chr33s.crypto.Interface.RC4DropConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### format?

> `optional` **format**: [`CipherFormat`](../wiki/@chr33s.crypto.Interface.CipherFormat)

Defined in: [cipher-core.ts:26](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L26)

***

### hasher?

> `optional` **hasher**: `unknown`

Defined in: [cipher-core.ts:28](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L28)

***

### iv?

> `optional` **iv**: [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:23](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L23)

***

### kdf?

> `optional` **kdf**: [`KDF`](../wiki/@chr33s.crypto.Interface.KDF)

Defined in: [cipher-core.ts:27](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L27)

***

### mode?

> `optional` **mode**: `BlockCipherModeFactory` \| *typeof* [`CBC`](../wiki/@chr33s.crypto.Class.CBC)

Defined in: [cipher-core.ts:24](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L24)

***

### padding?

> `optional` **padding**: [`Padding`](../wiki/@chr33s.crypto.Interface.Padding)

Defined in: [cipher-core.ts:25](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L25)

***

### salt?

> `optional` **salt**: `string` \| [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [cipher-core.ts:29](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L29)
